<script setup lang="ts">
import { ref, computed, watch } from 'vue';
import { language, languages, languageNames, browserLanguage, setLanguage, tIn, type Language } from '../i18n';
import { readPref, writePref } from '../prefs';
import StrokeIcon from '../components/StrokeIcon.vue';

// 语言提示：告诉访客当前界面语言，并提供切换。
// 第一次进入时出现一次；之后只在浏览器语言与界面语言不一致、且这个组合还没确认过时再出现（如换了浏览器语言）。
// 访客在这里或设置页改过语言、或点了「保持不变」，就记住当前组合，不再打扰。
const ACK_KEY = 'langPrompt';
const suggested = browserLanguage();
const combo = () => `${language.value}|${suggested ?? ''}`;
const acked = readPref(ACK_KEY);
const open = ref(!acked || (!!suggested && suggested !== language.value && acked !== combo()));

// 提示文字用浏览器语言显示，保证访客看得懂；浏览器语言不受支持时用当前界面语言
const shownIn = computed<Language>(() => suggested ?? language.value);
// 其他语言，浏览器语言排在最前并作为主按钮
const others = computed(() => {
  const rest = languages.filter(l => l !== language.value);
  return suggested && suggested !== language.value ? [suggested, ...rest.filter(l => l !== suggested)] : rest;
});
const primary = computed(() => (suggested && suggested !== language.value ? suggested : null));

function acknowledge() {
  writePref(ACK_KEY, combo());
  open.value = false;
}
watch(language, acknowledge);

function pick(l: Language) {
  setLanguage(l);
}
</script>

<template>
  <Transition name="lang-prompt">
    <section v-if="open" class="lang-prompt" role="region" :aria-label="tIn(shownIn, 'Web_LangPromptTitle', languageNames[language])" :lang="shownIn">
      <span class="globe" aria-hidden="true"><StrokeIcon name="Globe" :size="18" /></span>
      <div class="text">
        <strong>{{ tIn(shownIn, 'Web_LangPromptTitle', languageNames[language]) }}</strong>
        <span class="hint">{{ tIn(shownIn, 'Web_LangPromptHint') }}</span>
      </div>
      <div class="actions">
        <button v-for="l in others" :key="l" class="btn small" :class="{ primary: l === primary }" :lang="l" @click="pick(l)">
          {{ tIn(l, 'Web_LangPromptSwitch', languageNames[l]) }}
        </button>
        <button class="btn small link" @click="acknowledge">{{ tIn(shownIn, 'Web_LangPromptKeep') }}</button>
      </div>
    </section>
  </Transition>
</template>

<style scoped>
/* 底部居中的提示条；层级高于对话框遮罩，第一次进入时可以先切换语言再看使用说明 */
.lang-prompt {
  position: fixed; left: 50%; bottom: 26px; z-index: 55; translate: -50% 0; width: max-content; max-width: calc(100vw - 32px);
  display: flex; align-items: center; gap: 14px; padding: 12px 14px 12px 16px; border-radius: 16px;
  background: var(--surface-elevated); border: 1px solid var(--border); box-shadow: var(--shadow-dialog);
}
.globe { width: 36px; height: 36px; border-radius: 50%; display: grid; place-items: center; flex: none; background: var(--accent-container); color: var(--accent-text); }
.text { display: flex; flex-direction: column; gap: 2px; min-width: 0; }
.text strong { font-size: 14px; }
.hint { font-size: 12px; color: var(--text-muted); }
.actions { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
.lang-prompt-enter-active, .lang-prompt-leave-active { transition: opacity var(--motion-standard) var(--ease-standard), transform var(--motion-standard) var(--ease-standard); }
.lang-prompt-enter-from, .lang-prompt-leave-to { opacity: 0; transform: translateY(12px); }
:global(.reduced-motion) .lang-prompt-enter-from, :global(.reduced-motion) .lang-prompt-leave-to { transform: none; }

/* 手机：铺满宽度，放在底部导航上方，按钮换到下一行 */
@media (max-width: 768px) {
  .lang-prompt { left: 12px; right: 12px; bottom: calc(var(--mobile-nav-space) + 10px); translate: none; width: auto; max-width: none; flex-wrap: wrap; gap: 10px 12px; }
  .text { flex: 1; }
  .actions { width: 100%; justify-content: flex-end; }
}
</style>
