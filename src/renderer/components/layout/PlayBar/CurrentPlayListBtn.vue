<template>
  <div :class="$style.wrapper">
    <button
      ref="dom_btn"
      :class="$style.titleBtn"
      :aria-label="t('player__current_play_list')"
      @click.stop="handleTogglePopup"
    >
      <svg version="1.1" xmlns="http://www.w3.org/2000/svg" xlink="http://www.w3.org/1999/xlink" width="90%" viewBox="0 0 32 32" space="preserve">
        <use xlink:href="#icon-list-order" />
      </svg>
    </button>

    <base-popup v-model:visible="visible" :btn-el="dom_btn">
      <div :class="$style.popup">
        <div :class="$style.header">
          <div :class="$style.headerMain">
            <div :class="$style.headerTitle">{{ t('player__current_play_list') }}</div>
            <div :class="$style.headerDesc">{{ t('player__current_play_list_source', { name: currentListSourceName }) }}</div>
          </div>
          <div :class="$style.headerMeta">
            <span v-if="playMusicInfo.isTempPlay" :class="$style.tag">{{ t('list__play_later') }}</span>
            <span :class="$style.count">{{ list.length }}</span>
          </div>
        </div>

        <div v-if="list.length" :class="$style.listWrap" :style="{ height: popupListHeight }">
          <base-virtualized-list
            ref="listRef"
            v-slot="{ item, index }"
            :list="list"
            key-name="id"
            :item-height="itemHeight"
            container-class="scroll"
            :content-class="$style.list"
          >
            <button
              type="button"
              :class="[$style.item, {[$style.active]: activeIndex === index}, {[$style.disabled]: isItemDisabled(item)}]"
              :disabled="isItemDisabled(item)"
              :aria-current="activeIndex === index"
              @click="handlePlayMusic(index, item)"
            >
              <div :class="$style.itemIndex">
                <svg v-if="activeIndex === index" version="1.1" xmlns="http://www.w3.org/2000/svg" xlink="http://www.w3.org/1999/xlink" height="50%" viewBox="0 0 512 512" space="preserve">
                  <use xlink:href="#icon-play-outline" />
                </svg>
                <span v-else>{{ index + 1 }}</span>
              </div>
              <div :class="$style.itemMain">
                <div :class="$style.itemName">{{ getMusicName(item) }}</div>
                <div :class="$style.itemDesc">{{ getMusicSinger(item) }}</div>
              </div>
              <div :class="$style.itemMeta">
                <span :class="$style.itemSource">{{ getMusicSourceName(item) }}</span>
                <span :class="$style.itemTime">{{ getMusicDuration(item) }}</span>
              </div>
            </button>
          </base-virtualized-list>
        </div>

        <div v-else :class="$style.empty">{{ t('no_item') }}</div>
      </div>
    </base-popup>
  </div>
</template>

<script setup>
import { computed, nextTick, onBeforeUnmount, ref, shallowRef, watch } from '@common/utils/vueTools'
import { LIST_IDS } from '@common/constants'
import { playList } from '@renderer/core/player'
import { useI18n } from '@renderer/plugins/i18n'
import { sourceNames } from '@renderer/store'
import { downloadList } from '@renderer/store/download/state'
import { defaultList, loveList, tempListMeta, userLists } from '@renderer/store/list/state'
import { getList } from '@renderer/store/player/action'
import { playInfo, playMusicInfo } from '@renderer/store/player/state'

const t = useI18n()

const itemHeight = 54
const visible = ref(false)
const dom_btn = ref(null)
const listRef = ref(null)
const playerList = shallowRef([])

const syncPlayerList = () => {
  if (playInfo.playerListId == LIST_IDS.DOWNLOAD) return
  playerList.value = [...getList(playInfo.playerListId)]
}

const list = computed(() => {
  return playInfo.playerListId == LIST_IDS.DOWNLOAD
    ? downloadList
    : playerList.value
})

const getTempListSourceName = () => {
  if (!tempListMeta.id) return t('player__current_play_list_temp')
  if (/^board__/.test(tempListMeta.id)) return t('leaderboard')

  const source = /^([a-z]+)__/.exec(tempListMeta.id)?.[1]
  if (source && sourceNames.value[source]) return `${sourceNames.value[source]} ${t('song_list')}`

  return t('player__current_play_list_temp')
}

const currentListSourceName = computed(() => {
  switch (playInfo.playerListId) {
    case LIST_IDS.DEFAULT:
      return t(defaultList.name)
    case LIST_IDS.LOVE:
      return t(loveList.name)
    case LIST_IDS.DOWNLOAD:
      return t('download')
    case LIST_IDS.TEMP:
      return getTempListSourceName()
    default: {
      const userList = userLists.find(item => item.id == playInfo.playerListId)
      return userList?.name ?? '-'
    }
  }
})

const activeIndex = computed(() => {
  if (playMusicInfo.isTempPlay) return -1
  return playInfo.playerPlayIndex
})

const popupListHeight = computed(() => {
  return `${Math.min(Math.max(list.value.length, 1), 6) * itemHeight}px`
})

const getTargetScrollIndex = () => {
  if (activeIndex.value > -1) return activeIndex.value
  return playInfo.playerPlayIndex > -1 ? playInfo.playerPlayIndex : -1
}

const scrollToCurrent = () => {
  const index = getTargetScrollIndex()
  if (index < 0 || !listRef.value?.scrollToIndex) return
  void nextTick(() => {
    requestAnimationFrame(() => {
      listRef.value?.scrollToIndex(index, -(itemHeight * 2))
    })
  })
}

const handleListUpdate = ids => {
  if (!playInfo.playerListId || playInfo.playerListId == LIST_IDS.DOWNLOAD) return
  if (!ids.includes(playInfo.playerListId)) return
  syncPlayerList()
  if (visible.value) scrollToCurrent()
}

const handleDownloadListUpdate = () => {
  if (playInfo.playerListId != LIST_IDS.DOWNLOAD || !visible.value) return
  scrollToCurrent()
}

watch(() => playInfo.playerListId, () => {
  syncPlayerList()
  if (visible.value) scrollToCurrent()
}, { immediate: true })

watch(() => visible.value, visible => {
  if (!visible) return
  syncPlayerList()
  scrollToCurrent()
})

watch(() => playInfo.playerPlayIndex, () => {
  if (!visible.value) return
  scrollToCurrent()
})

window.app_event.on('myListUpdate', handleListUpdate)
window.app_event.on('downloadListUpdate', handleDownloadListUpdate)

onBeforeUnmount(() => {
  window.app_event.off('myListUpdate', handleListUpdate)
  window.app_event.off('downloadListUpdate', handleDownloadListUpdate)
})

const getMusicInfo = item => {
  return 'progress' in item ? item.metadata.musicInfo : item
}

const getMusicName = item => {
  return getMusicInfo(item).name
}

const getMusicSinger = item => {
  return getMusicInfo(item).singer || '--'
}

const getMusicDuration = item => {
  return getMusicInfo(item).interval || '--/--'
}

const getMusicSourceName = item => {
  const source = getMusicInfo(item).source
  return sourceNames.value[source] ?? source
}

const isItemDisabled = item => {
  return 'progress' in item && !item.isComplate
}

const handleTogglePopup = () => {
  visible.value = !visible.value
}

const handlePlayMusic = (index, item) => {
  if (!playInfo.playerListId || isItemDisabled(item)) return
  visible.value = false
  playList(playInfo.playerListId, index)
}
</script>

<style lang="less" module>
@import '@renderer/assets/styles/layout.less';

.wrapper {
  height: 100%;
  flex: none;
  position: relative;
}

.titleBtn {
  flex: none;
  height: 100%;
  width: 24px;
  transition: @transition-fast;
  transition-property: color, opacity;
  display: flex;
  flex-flow: column nowrap;
  justify-content: center;
  align-items: center;
  background-color: transparent;
  border: none;
  padding: 0;
  color: var(--color-button-font);
  opacity: .6;
  cursor: pointer;

  svg {
    filter: drop-shadow(0 0 1px rgba(0, 0, 0, 0.2));
  }

  &:hover,
  &:active {
    opacity: 1;
  }
}

.popup {
  width: 380px;
  max-width: min(380px, calc(100vw - 48px));
  color: var(--color-font);
}

.header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
  padding-bottom: 10px;
  border-bottom: 1px solid var(--color-primary-light-100-alpha-900);
}

.headerMain {
  min-width: 0;
  flex: auto;
}

.headerTitle {
  .mixin-ellipsis-1();
  font-size: 13px;
  font-weight: 700;
  color: var(--color-font-label);
}

.headerDesc {
  .mixin-ellipsis-1();
  margin-top: 4px;
  font-size: 12px;
  color: var(--color-550);
}

.headerMeta {
  flex: none;
  display: flex;
  align-items: center;
  gap: 8px;
}

.tag,
.count {
  height: 20px;
  padding: 0 8px;
  border-radius: 10px;
  font-size: 12px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background-color: var(--color-primary-light-100-alpha-900);
  color: var(--color-font-label);
}

.listWrap {
  margin-top: 10px;
}

.list {
  contain: strict;
}

.item {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 0 10px;
  background-color: transparent;
  border: none;
  border-radius: @radius-border;
  color: var(--color-font);
  text-align: left;
  cursor: pointer;
  transition: @transition-fast;
  transition-property: background-color, color, opacity;

  &:hover {
    background-color: var(--color-primary-light-100-alpha-900);
  }

  &:disabled {
    cursor: not-allowed;
  }
}

.active {
  background-color: var(--color-primary-light-100-alpha-900);

  .itemIndex,
  .itemName {
    color: var(--color-primary);
  }
}

.disabled {
  opacity: .45;
}

.itemIndex {
  flex: none;
  width: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  color: var(--color-550);
}

.itemMain {
  flex: auto;
  min-width: 0;
}

.itemName {
  .mixin-ellipsis-1();
  font-size: 13px;
  color: var(--color-font-label);
}

.itemDesc {
  .mixin-ellipsis-1();
  margin-top: 4px;
  font-size: 12px;
  color: var(--color-550);
}

.itemMeta {
  flex: none;
  width: 82px;
  display: flex;
  flex-flow: column nowrap;
  align-items: flex-end;
  justify-content: center;
  gap: 4px;
  min-width: 0;
}

.itemSource {
  .mixin-ellipsis-1();
  max-width: 100%;
  padding: 1px 6px;
  border-radius: 999px;
  font-size: 11px;
  color: var(--color-500);
  background-color: var(--color-primary-light-100-alpha-900);
}

.itemTime {
  font-size: 12px;
  color: var(--color-550);
}

.empty {
  padding: 24px 0 14px;
  text-align: center;
  font-size: 13px;
  color: var(--color-550);
}
</style>
