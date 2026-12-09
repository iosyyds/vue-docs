<!-- Google AdSense 广告位（ins 始终驻留 DOM，填充后才展开，避免空白占位） -->
<template>
  <div class="ad-unit" :class="[wrapperClass, { 'is-filled': filled }]">
    <span class="ad-unit-label">广告</span>
    <ins
      ref="insRef"
      class="adsbygoogle"
      style="display: block; text-align: center;"
      data-ad-client="ca-pub-7156604582462189"
      :data-ad-slot="slot"
      :data-ad-format="format"
      :data-ad-layout="layout || null"
      :data-ad-layout-key="layoutKey || null"
      data-full-width-responsive="true"
    ></ins>
  </div>
</template>

<script setup>
const props = defineProps({
  // 广告位 ID（AdSense 后台「广告单元」编号）
  slot: { type: [String, Number], required: true },
  // auto：自适应展示广告；fluid：原生信息流 / 文章内嵌；autorelaxed：多重广告
  format: { type: String, default: "auto" },
  // 文章内嵌布局：in-article；信息流布局：in-feed
  layout: { type: String, default: "" },
  // 信息流广告的 layout-key（AdSense 后台生成代码中若带 -xx+xx 串则填这里）
  layoutKey: { type: String, default: "" },
  wrapperClass: { type: String, default: "" },
});

const insRef = ref(null);
const filled = ref(false);
let ro = null;
let timer = null;

const check = () => {
  const ins = insRef.value;
  if (!ins) return;
  filled.value = ins.offsetHeight > 8;
};

onMounted(() => {
  nextTick(() => {
    try {
      // 必须在 ins 已在 DOM 后推送，否则请求不会发出
      (window.adsbygoogle = window.adsbygoogle || []).push({});
    } catch (err) {
      // adsbygoogle.js 尚未加载完成时静默入队，不影响页面
    }
    // 监听广告真实高度：填充出内容才展开，始终为空则保持完全收起
    if (typeof ResizeObserver !== "undefined") {
      ro = new ResizeObserver(check);
      ro.observe(insRef.value);
    }
    check();
    // 兜底轮询：部分场景（广告延迟注入）RO 不触发
    let n = 0;
    timer = setInterval(() => {
      check();
      if (filled.value || ++n >= 12) clearInterval(timer);
    }, 1000);
  });
});

onBeforeUnmount(() => {
  ro?.disconnect();
  if (timer) clearInterval(timer);
});
</script>

<style lang="scss" scoped>
.ad-unit {
  position: relative;
  margin: 0;
  padding: 0;
  border: 0;
  border-radius: 16px;
  background: transparent;
  box-shadow: none;
  height: 0;
  overflow: hidden;

  .ad-unit-label {
    position: absolute;
    top: 6px;
    left: 12px;
    font-size: 11px;
    letter-spacing: 2px;
    opacity: 0.35;
    user-select: none;
    pointer-events: none;
  }

  .adsbygoogle {
    width: 100%;
  }

  // 真正填充出广告后才展开卡片，未填充时高度为 0 不占版面
  &.is-filled {
    margin: 1.5rem 0;
    padding: 12px;
    background: var(--main-card-background);
    border: 1px solid var(--main-card-border);
    box-shadow: 0 2px 10px -6px var(--main-border-shadow);
    height: auto;
  }
}

.home-ad {
  &.is-filled {
    margin: 1.2rem 0;
  }
}

.sidebar-ad {
  &.is-filled {
    margin: 0 0 1rem;
  }
}

.article-ad {
  &.is-filled {
    margin: 2rem 0;
  }
}
</style>
