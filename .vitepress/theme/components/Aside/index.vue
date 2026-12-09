<template>
  <aside class="main-aside">
    <Hello v-if="theme.aside.hello.enable" class="weidgets" />
    <div class="sticky">
      <Toc v-if="theme.aside.toc.enable && showToc" class="weidgets" />
      <Countdown class="weidgets" />
      <Tags v-if="theme.aside.tags.enable" class="weidgets" />
      <SiteData v-if="theme.aside.siteData.enable" class="weidgets" />
      <!-- 广告位按页面类型分配，避免单页广告过多 -->
      <!-- 首页：正方形单元广告（1698913876）+ 侧面信息流（6411588039） -->
      <template v-if="variant === 'home'">
        <AdUnit slot="1698913876" format="auto" wrapper-class="sidebar-ad" />
        <AdUnit slot="6411588039" format="fluid" wrapper-class="sidebar-ad" />
      </template>
      <!-- 文章页：纵向广告（6533742505） -->
      <template v-else-if="variant === 'post'">
        <AdUnit slot="6533742505" format="auto" wrapper-class="sidebar-ad" />
      </template>
    </div>
  </aside>
</template>

<script setup>
const { theme } = useData();
const props = defineProps({
  // 显示目录
  showToc: {
    type: Boolean,
    default: false,
  },
  // 页面类型：home / post / page（page 不展示广告）
  variant: {
    type: String,
    default: "page",
  },
});
</script>

<style lang="scss" scoped>
.main-aside {
  padding-left: 1rem;
  display: flex;
  flex-direction: column;
  animation: fade-up 0.6s 0.3s backwards;
  .weidgets {
    padding: 18px;
    margin-bottom: 1rem;
    :deep(.title) {
      margin-bottom: 12px;
      font-weight: bold;
      display: flex;
      align-items: center;
      opacity: 0.75;
      .iconfont {
        opacity: 0.6;
        margin-right: 6px;
      }
      .title-name {
        opacity: 0.8;
      }
    }
  }
  .sticky {
    position: sticky;
    top: calc(60px + 1rem);
    .weidgets {
      animation: fade-up 0.6s 0.4s backwards;
      &:last-child {
        margin-bottom: 0;
      }
    }
  }
}
</style>
