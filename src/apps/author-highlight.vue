<script>
import {
  CdxButton,
  CdxDialog,
  CdxMessage,
  CdxProgressBar,
} from "@wikimedia/codex";
import { api, get_case_origin } from "../shared.js";
import { get_authorship_data } from "../page-actions/WikiWhoActions.js";
import ConfirmDialog from "./components/confirm_dialog.vue";

const EDIT_TEXT_KEY = "ainb-author-highlight-edit-text";
const TOP_CONTRIBUTORS_LIMIT = 5;

export default {
  components: {
    CdxButton,
    CdxDialog,
    CdxMessage,
    CdxProgressBar,
    ConfirmDialog,
  },
  props: {
    article: { type: String, required: true },
    username: { type: String, required: true },
  },
  data() {
    return {
      open: false,
      confirm_open: false,
      loading: false,
      error_message: "",
      stats_text: "",
      segments: [],
      user_tokens_size: 0,
      selected_username: "",
      loaded_username: "",
      current_region: 0,
      loaded_tokens: null,
      loaded_text: "",
      loaded_totals: null,
      top_contributors: [],
    };
  },
  computed: {
    dialog_subtitle() {
      const base = `Highlighting content authored by User:${this.selected_username}`;
      return this.stats_text ? `${base} · ${this.stats_text}` : base;
    },

    has_highlighted_text() {
      return this.segments.some((segment) => segment.mine && segment.text);
    },

    // marked segments less than 200 chars apart count as one region.
    regions() {
      const regions = [];
      let current = null;
      let gap = 0;
      this.segments.forEach((seg, i) => {
        if (seg.mine) {
          if (current && gap < 200) current.end = i;
          else regions.push((current = { start: i, end: i }));
          gap = 0;
        } else {
          gap += seg.text.length;
        }
      });
      return regions;
    },
  },

  mounted() {
    this.show(this.username);
  },

  methods: {
    open_edit() {
      const updated_wikitext = this.segments
        .filter((segment) => !segment.mine)
        .map((segment) => segment.text)
        .join("");
      const case_name = get_case_origin(this.article);
      const summary = `[[WP:LLMPRV|Presumptive removal of LLM-generated content]]${
        case_name ? `, see [[${case_name}]]` : ""
      }`;

      sessionStorage.setItem(
        EDIT_TEXT_KEY,
        JSON.stringify({
          title: this.article,
          text: updated_wikitext,
          username: this.selected_username,
          summary,
        }),
      );
      window.open(mw.util.getUrl(this.article, { action: "edit" }), "_blank");
      this.confirm_open = false;
    },

    async show(username, { force = false } = {}) {
      this.selected_username = username;
      this.open = true;
      this.error_message = "";
      if (force || this.loaded_username !== username) {
        this.segments = [];
        this.stats_text = "";
        this.current_region = 0;
        this.loading = true;
        try {
          await this.load();
          this.loaded_username = username;
        } catch (err) {
          this.error_message = err.message || "Lookup failed.";
        } finally {
          this.loading = false;
        }
      }
      if (!this.error_message) this.go_to_region(this.current_region);
    },

    retry() {
      this.show(this.selected_username, { force: true });
    },

    select_contributor(contributor) {
      if (!this.loaded_tokens || contributor.name === this.selected_username) {
        return;
      }
      this.error_message = "";
      this.selected_username = contributor.name;
      this.loaded_username = contributor.name;
      this.build_segments(contributor.userid);
      this.go_to_region(0);
    },

    go_to_region(index) {
      const n = this.regions.length;
      if (!n) return;
      this.current_region = ((index % n) + n) % n; // wraps around
      this.$nextTick(() => {
        const start = this.regions[this.current_region].start;
        this.$refs.content
          ?.querySelector(`mark[data-seg="${start}"]`)
          ?.scrollIntoView({ block: "center", behavior: "instant" });
      });
    },

    build_segments(userid) {
      const text = this.loaded_text;
      const total_tokens = this.loaded_tokens;
      const lower = text.toLowerCase();
      const segs = [];
      const add = (t, mine) => {
        const last = segs[segs.length - 1];
        if (last && last.mine === mine) last.text += t;
        else if (t) segs.push({ text: t, mine });
      };

      let pos = 0;
      let user_tokens_size = 0;
      let user_chars_size = 0;
      for (const t of total_tokens) {
        const isMine = t.editor === userid;
        if (isMine) {
          user_tokens_size++;
          user_chars_size += t.str.length;
        }
        const idx = lower.indexOf(t.str.toLowerCase(), pos);
        if (idx === -1 || idx - pos > 300) continue; // can't place token
        const gap = text.slice(pos, idx);
        const last = segs[segs.length - 1];
        add(gap, isMine && !gap.trim() && !!last?.mine);
        add(text.slice(idx, idx + t.str.length), isMine);
        pos = idx + t.str.length;
      }
      add(text.slice(pos), false);

      const { chars: total_chars_size, tokens: total_tokens_size } =
        this.loaded_totals;
      const pct = user_chars_size
        ? ((user_chars_size / total_chars_size) * 100).toFixed(1)
        : "0";

      this.segments = segs;
      this.user_tokens_size = user_tokens_size;
      this.stats_text = `${pct}% (${user_chars_size}/${total_chars_size} characters) · ${user_tokens_size}/${total_tokens_size} tokens`;
    },

    async resolve_top_contributors(
      total_tokens,
      total_chars_size,
      target_userid,
    ) {
      if (!total_tokens?.length || !total_chars_size) {
        this.top_contributors = [];
        return;
      }

      const chars_by_editor = new Map();
      for (const t of total_tokens) {
        if (!t.editor) continue;
        chars_by_editor.set(
          t.editor,
          (chars_by_editor.get(t.editor) || 0) + t.str.length,
        );
      }

      const top = [...chars_by_editor.entries()]
        .sort((a, b) => b[1] - a[1])
        .slice(0, TOP_CONTRIBUTORS_LIMIT);

      if (target_userid && !top.some(([id]) => id === target_userid)) {
        top.push([target_userid, chars_by_editor.get(target_userid) || 0]);
      }

      const numeric_ids = top
        .map(([id]) => id)
        .filter((id) => /^\d+$/.test(id));
      const names_by_id = new Map();

      if (numeric_ids.length) {
        try {
          const res = await api.get({
            action: "query",
            list: "users",
            ususerids: numeric_ids.join("|"),
            formatversion: 2,
          });
          for (const user of res.query?.users || []) {
            if (user.userid && user.name) {
              names_by_id.set(String(user.userid), user.name);
            }
          }
        } catch {
          //fall back to raw IDs if user lookup fails.
        }
      }

      this.top_contributors = top.map(([userid, chars]) => {
        const fallback = userid.startsWith("0|")
          ? userid.slice(2)
          : `User #${userid}`;
        const name =
          userid === target_userid
            ? this.username
            : names_by_id.get(userid) || fallback;
        return {
          userid,
          name,
          pct: ((chars / total_chars_size) * 100).toFixed(1),
        };
      });
    },

    async load() {
      const data = await get_authorship_data(
        this.article,
        this.selected_username,
      );
      if (data.error) throw new Error(data.error);

      if (!this.loaded_tokens) {
        const r = await api.get({
          action: "query",
          prop: "revisions",
          revids: data.rev_id,
          rvprop: "content",
          rvslots: "main",
          formatversion: 2,
        });
        this.loaded_text = r.query.pages[0].revisions[0].slots.main.content;
        this.loaded_tokens = data.total_tokens;
        this.loaded_totals = {
          chars: data.total_chars_size,
          tokens: data.total_tokens_size,
        };
        await this.resolve_top_contributors(
          data.total_tokens,
          data.total_chars_size,
          data.userid,
        );
      }

      this.build_segments(data.userid);
    },
  },
};
</script>

<template>
  <div>
    <cdx-dialog
      v-model:open="open"
      class="ainb-highlight-dialog"
      :title="article"
      :subtitle="dialog_subtitle"
      close-button-label="Close"
    >
      <div
        v-if="top_contributors.length && !loading"
        class="ainb-highlight-toolbar"
      >
        <div class="ainb-contributors">
          <span class="ainb-toolbar-label">Top contributors:</span>
          <button
            v-for="c in top_contributors"
            :key="c.userid"
            type="button"
            class="ainb-contributor-pill"
            :class="{
              'is-active':
                c.name.toLowerCase() === selected_username.toLowerCase(),
            }"
            @click="select_contributor(c)"
          >
            User:{{ c.name }} ({{ c.pct }}%)
          </button>
        </div>
      </div>

      <div v-if="loading" class="ainb-highlight-loading">
        <cdx-progress-bar aria-label="Loading authorship data" />
        <p>Loading authorship data…</p>
      </div>
      <cdx-message v-else-if="error_message" type="error" :inline="false">
        <div class="ainb-highlight-error">
          <span>{{ error_message }}</span>
          <cdx-button size="small" @click="retry">Retry</cdx-button>
        </div>
      </cdx-message>
      <div v-else-if="!user_tokens_size">
        <cdx-message type="success">
          No content authored by User:{{ selected_username }} was found in the
          current revision.
        </cdx-message>
      </div>
      <div v-else-if="!has_highlighted_text">
        <cdx-message type="warning">
          WikiWho attributes {{ user_tokens_size }} tokens to User:{{
            selected_username
          }}, but they could not be highlighted.
        </cdx-message>
      </div>
      <div v-else ref="content" class="ainb-highlight-code">
        <template v-for="(seg, i) in segments">
          <mark
            v-if="seg.mine"
            :key="i"
            :data-seg="i"
            style="background: #ffe066; color: #202122"
          >{{ seg.text }}</mark>
          <span v-else :key="'else' + i">{{ seg.text }}</span>
        </template>
      </div>
      <template #footer>
        <div class="ainb-footer">
          <div class="ainb-nav">
            <template v-if="regions.length">
              <cdx-button
                aria-label="Previous highlighted region"
                @click="go_to_region(current_region - 1)"
              >
                ◀
              </cdx-button>
              <span>{{ current_region + 1 }} / {{ regions.length }} regions</span>
              <cdx-button
                aria-label="Next highlighted region"
                @click="go_to_region(current_region + 1)"
              >
                ▶
              </cdx-button>
            </template>
          </div>
          <cdx-button
            action="destructive"
            :disabled="!has_highlighted_text"
            @click="confirm_open = true"
          >
            Remove all content authored by this user
          </cdx-button>
        </div>
      </template>
    </cdx-dialog>

    <ConfirmDialog
      v-model:open="confirm_open"
      title="Are you sure you want to remove this content?"
      @confirm="open_edit"
    >
      <!-- another hack to avoid cdx styling first child -->
      <div></div>
      <cdx-message type="error">
        Blanket removal of a user's content is almost never appropriate because
        it is likely to break sentences and template syntax.
      </cdx-message>

      <p>
        Where possible, you should instead try
        <strong>reverting to an older revision</strong> of the article from
        before the user's edits. Ideally, you'd then re-apply any worthwhile
        edits made in between.
      </p>
      <p>Do you still want to continue to the edit page?</p>
    </ConfirmDialog>
  </div>
</template>

<style>
.ainb-highlight-dialog {
  width: min(92vw, 960px);
  max-width: none;
}
.ainb-highlight-dialog .cdx-dialog__body {
  display: flex;
  flex-direction: column;
  overflow: hidden;
}
.ainb-highlight-toolbar {
  flex-shrink: 0;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  margin-bottom: 10px;
}
.ainb-contributors {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px;
}
.ainb-toolbar-label {
  font-size: 0.85em;
  color: var(--ainb-color-subtle);
}
.ainb-contributor-pill {
  padding: 2px 8px;
  border: 1px solid var(--ainb-border-color-subtle);
  border-radius: 999px;
  background: var(--ainb-background-color-neutral);
  color: var(--ainb-color-base);
  font-size: 0.8em;
  cursor: pointer;
}
.ainb-contributor-pill:hover {
  border-color: var(--ainb-border-color-base);
}
.ainb-contributor-pill.is-active {
  background: var(--ainb-background-color-progressive-subtle);
  border-color: var(--ainb-color-progressive);
  color: var(--ainb-color-progressive);
  font-weight: 600;
}
.ainb-highlight-loading {
  padding: 24px 0;
  text-align: center;
  color: var(--ainb-color-subtle);
}
.ainb-highlight-loading p {
  margin: 10px 0 0;
  font-size: 0.9em;
}
.ainb-highlight-error {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}
.ainb-highlight-code {
  flex: 1 1 auto;
  min-height: 0;
  overflow-y: auto;
  padding: 12px 14px;
  border: 1px solid var(--ainb-border-color-subtle);
  border-radius: 2px;
  background: var(--ainb-background-color-neutral);
  color: var(--ainb-color-base);
  white-space: pre-wrap;
  overflow-wrap: anywhere;
  font-family: monospace;
  font-size: 0.85em;
  line-height: 1.5;
}
.ainb-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  width: 100%;
}
.ainb-nav {
  display: flex;
  align-items: center;
  gap: 8px;
}
.ainb-nav span {
  min-width: 8em;
  text-align: center;
  font-variant-numeric: tabular-nums;
}
</style>
