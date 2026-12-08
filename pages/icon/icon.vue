<template>
  <DemoPage title="Icon">
    <view class="demo-icon">
      <z-tabs v-model:active="tab" sticky custom-navbar>
        <z-tab title="用法示例">
          <demo-block title="基础用法">
            <view class="list">
              <view class="item">
                <z-icon
                  :name="demoIcon"
                  size="68rpx"
                  @click="onClick(demoIcon)"
                />
              </view>
              <view class="item">
                <z-icon
                  :name="demoImage"
                  size="68rpx"
                  @click="onClick(demoImage)"
                />
              </view>
            </view>
          </demo-block>
          
          <demo-block title="提示信息">
            <view class="list">
              <view class="item">
                <z-icon
                  :name="demoIcon"
                  size="64rpx"
                  dot
                  @click="onClick(demoIcon)"
                />
              </view>
              <view class="item">
                <z-icon
                  :name="demoIcon"
                  size="64rpx"
                  badge="9"
                  @click="onClick(demoIcon)"
                />
              </view>
              <view class="item">
                <z-icon
                  :name="demoIcon"
                  size="64rpx"
                  badge="99+"
                  @click="onClick(demoIcon)"
                />
              </view>
            </view>
          </demo-block>
          
          <demo-block title="图标颜色">
            <view class="list">
              <view class="item">
                <z-icon
                  :name="demoIcon"
                  size="64rpx"
                  color="#1989fa"
                  @click="onClick(demoIcon)"
                />
              </view>
              <view class="item">
                <z-icon
                  :name="demoIcon"
                  size="64rpx"
                  color="#07c160"
                  @click="onClick(demoIcon)"
                />
              </view>
            </view>
          </demo-block>
          
          <demo-block title="图标大小">
            <view class="list">
              <view class="item">
                <z-icon :name="demoIcon" size="50" @click="onClick(demoIcon)" />
              </view>
              <view class="item" style="margin-left: 20rpx">
                <z-icon :name="demoIcon" size="80" @click="onClick(demoIcon)" />
              </view>
            </view>
          </demo-block>
        </z-tab>
        <z-tab title="基础图标">
          <demo-block
            v-for="group in basicGroups"
            :key="group.title"
            :title="`${group.title}（${group.icons.length}）`"
          >
            <view class="list">
              <view
                class="item rpx-flex-col rpx-gap-10 rpx-px-10 rpx-box-border"
                v-for="(item, index) in group.icons"
                :key="index"
              >
                <z-icon
                  :name="item"
                  size="64rpx"
                  custom-class="icon"
                  @click="onClick(item)"
                />
                <text class="rpx-text-size-s rpx-text-greyDark rpx-wrap">{{ item }}</text>
              </view>
            </view>
          </demo-block>
        </z-tab>
        <z-tab title="线性图标">
          <demo-block
            v-for="group in outlineGroups"
            :key="group.title"
            :title="`${group.title}（${group.icons.length}）`"
          >
            <view class="list">
              <view
                class="item  rpx-flex-col rpx-gap-10 rpx-px-10 rpx-box-border"
                v-for="(item, index) in group.icons"
                :key="index"
              >
                <z-icon
                  :name="item"
                  size="64rpx"
                  custom-class="icon"
                  @click="onClick(item)"
                />
                <text class="rpx-text-size-s rpx-text-greyDark rpx-wrap">{{ item }}</text>
              </view>
            </view>
          </demo-block>
        </z-tab>
        <z-tab title="面性图标">
          <demo-block
            v-for="group in filledGroups"
            :key="group.title"
            :title="`${group.title}（${group.icons.length}）`"
          >
            <view class="list">
              <view
                class="item rpx-flex-col rpx-gap-10 rpx-px-10 rpx-box-border"
                v-for="(item, index) in group.icons"
                :key="index"
              >
                <z-icon
                  :name="item"
                  size="64rpx"
                  custom-class="icon"
                  @click="onClick(item)"
                />
                <text class="rpx-text-size-s rpx-text-greyDark rpx-wrap">{{ item }}</text>
              </view>
            </view>
          </demo-block>
        </z-tab>
      </z-tabs>
    </view>
  </DemoPage>
</template>

<script setup lang="ts">
import { ref } from 'vue'
// @ts-ignore
import iconData from '../../common/js/iconfont.js'

interface IconGroup {
  title: string
  icons: string[]
}

// 分类展示顺序
const categoryOrder = [
  '方向与操作',
  '提示与状态',
  '编辑与排版',
  '数据与图表',
  '文件与文档',
  '用户与账号',
  '商业与金融',
  '设备与硬件',
  '媒体与娱乐',
  '品牌与标志',
  '通用与其它'
]

// 品牌类图标（含各尺寸/填充变体）
const brandIcons = new Set([
  'alibaba',
  'antdesign',
  'ant-cloud',
  'behance',
  'googleplus',
  'medium',
  'google',
  'IE',
  'amazon',
  'slack',
  'alipay',
  'taobao',
  'zhihu',
  'HTML',
  'linkedin',
  'yahoo',
  'facebook',
  'skype',
  'CodeSandbox',
  'chrome',
  'codepen',
  'aliwangwang',
  'apple',
  'android',
  'sketch',
  'Gitlab',
  'dribbble',
  'instagram',
  'reddit',
  'windows',
  'yuque',
  'Youtube',
  'weibo',
  'whatsapp',
  'miniprogram',
  'wechat',
  'github',
  'twitter',
  'QQ',
  'dingtalk',
  'dropbox'
])

// 个别图标的分类修正
const categoryOverride: Record<string, string> = {
  'time-circle': '通用与其它',
  'time-circle-fill': '通用与其它',
  timeout: '通用与其它',
  'eye-close': '通用与其它',
  'eyeclose-fill': '通用与其它',
  'hide-key': '通用与其它',
  carryout: '通用与其它',
  'carryout-fill': '通用与其它',
  block: '通用与其它',
  index: '数据与图表',
  'calendar-check': '通用与其它',
  'calendar-check-fill': '通用与其它'
}

// 去掉填充后缀，便于识别同一图标的线性/面性版本
const stripFill = (name: string) =>
  name
    .replace(/-circle-fill$/, '')
    .replace(/-square-fill$/, '')
    .replace(/-circle-f$/, '')
    .replace(/-square-f$/, '')
    .replace(/-fill$/, '')

// 按先后顺序匹配语义分类
const categoryRules: {
  title: string
  test: (name: string, tokens: string[], base: string) => boolean
}[] = [
  {
    title: '文件与文档',
    test: (name, _tokens, base) =>
      /^(file|folder)/.test(name) ||
      /(^|-)file($|-)/.test(name) ||
      [
        'book',
        'snippets',
        'read',
        'audit',
        'diff',
        'batchfolding',
        'report',
        'attachment',
        'image',
        'idcard',
        'project',
        'detail',
        'solution',
        'filedone',
        'filesync',
        'filesearch',
        'fileprotect',
        'folder-view'
      ].includes(base)
  },
  {
    title: '编辑与排版',
    test: (name, tokens) =>
      /(bold|italic|underline|strikethrough|align-|indent|outdent|font|line-height|column|colum-|border|radius-|pic-|bg-colors|highlight|formatpainter|translate|scissor|deletecolumn|vertical-align)/.test(
        name
      ) ||
      ['edit', 'clear', 'delete', 'delete-key', 'code', 'menu', 'line', 'unorderedlist', 'orderedlist'].some(
        (token) => tokens.includes(token)
      ) ||
      name === 'number'
  },
  {
    title: '数据与图表',
    test: (name, tokens) =>
      /chart|insertrow|deleterow/.test(name) ||
      [
        'table',
        'table1',
        'database',
        'boxplot',
        'heatmap',
        'funnelplot',
        'fund',
        'stock',
        'rise',
        'fall',
        'dashboard',
        'percentage',
        'sliders',
        'control',
        'subnode',
        'sisternode',
        'partition',
        'function',
        'storedprocedure',
        'console',
        'api',
        'codelibrary',
        'branches',
        'fork',
        'deploymentunit',
        'gateway',
        'cluster',
        'index',
        'pointmap'
      ].some((token) => tokens.includes(token)) ||
      /merge-cells|solit-cells|^field-/.test(name)
  },
  {
    title: '用户与账号',
    test: (name, tokens) =>
      /group|user|team/.test(name) ||
      ['man', 'woman', 'switchuser', 'contacts'].some((token) => tokens.includes(token))
  },
  {
    title: '商业与金融',
    test: (name, tokens) =>
      /money|dollar|euro|pound|yuan|gold|trophy|crown|gift|wallet|bank|shop|transaction|accountbook|creditcard|redenvelope|insurance|securityscan|propertysafety|safetycertificate|reconciliation/.test(
        name
      ) || tokens.includes('ci')
  },
  {
    title: '媒体与娱乐',
    test: (name, tokens) =>
      /video|audio|sound|play|pause|backward|forward|gif/.test(name) ||
      ['stop', 'step', 'fast'].some((token) => tokens.includes(token))
  },
  {
    title: '提示与状态',
    test: (name, tokens) =>
      /info|question|warning|error|alert|exclaim|copyright|trademark|verified|issues/.test(name) ||
      ['clear', 'dash'].some((token) => tokens.includes(token))
  },
  {
    title: '设备与硬件',
    test: (name, tokens) =>
      /mobile|tablet|desktop|laptop|monitor|printer|camera|usb|wifi|qrcode|barcode|scan|cloud|server|sever|container|robot|disconnect|phone/.test(
        name
      ) || tokens.includes('car')
  },
  {
    title: '方向与操作',
    test: (name) =>
      /right|left|up|down|arrow|caret|circle|square|plus|minus|check|close|fullscreen|zoom|swap|sort|rollback|undo|redo|reload|sync|retweet|login|logout|enter|export|import|totop|download|upload|shrink|expand|collapse|compress|expend|drag|select|ellipsis|share|poweroff|aim/.test(
        name
      )
  }
]

const classifyIcon = (name: string): string => {
  if (categoryOverride[name]) return categoryOverride[name]
  const base = stripFill(name)
  if (brandIcons.has(name) || brandIcons.has(base) || brandIcons.has(stripFill(base))) {
    return '品牌与标志'
  }
  const lower = name.toLowerCase()
  const tokens = lower.split('-')
  for (const rule of categoryRules) {
    if (rule.test(lower, tokens, base.toLowerCase())) return rule.title
  }
  return '通用与其它'
}

// 按语义分类生成分组数据
const groupIcons = (icons: string[]): IconGroup[] => {
  const map: Record<string, string[]> = {}
  categoryOrder.forEach((title) => (map[title] = []))
  icons.forEach((name) => map[classifyIcon(name)].push(name))
  return categoryOrder
    .filter((title) => map[title].length)
    .map((title) => ({ title, icons: map[title] }))
}

const basicGroups: IconGroup[] = [
  {
    title: '方向与箭头',
    icons: iconData.basic.filter((name: string) => !/circle/.test(name))
  },
  {
    title: '圆形图标',
    icons: iconData.basic.filter((name: string) => /circle/.test(name))
  }
]
const outlineGroups = groupIcons(iconData.outline)
const filledGroups = groupIcons(iconData.filled)

const tab = ref(0)
const demoIcon = 'smile'
const demoImage =
  'https://cdn.zebraui.com/zebra-ui/images/assets/demo-select.png'
const onClick = (name: string) => {
  uni.setClipboardData({
    data: name
  })
}
</script>

<style scoped lang="scss">
.demo-icon {
  // color: var(--z-text-color);

  .list {
    display: flex;
    flex-wrap: wrap;

    .item {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      width: 25%;
      height: 150rpx;
    }

    .item:active {
      background-color: var(--z-line-color);
    }
  }
}
</style>
