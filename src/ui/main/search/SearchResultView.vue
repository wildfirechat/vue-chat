<template>
    <section v-if="(query && query.length) || showHint"
             ref="floatingPanel"
             class="search-result-floating"
             :style="floatingStyle"
             @mousedown.prevent>
        <div class="search-result">
            <ul>
                <li class="category-item" v-if="sharedSearchState.userSearchResult.length > 0">
                    <label>{{ sharedSearchState.searchDomainInfo ? `在 ${sharedSearchState.searchDomainInfo.name} 中的搜索结果` : $t('search.new_user') }}</label>
                    <ul>
                        <li v-for="(user, index) in toShowUserList" :key="index">
                            <div class="search-result-item contact" @click.stop="chatToContact(user)">
                                <img :src="user.portrait">
                                <span class="single-line">{{ user.displayName }}</span>
                                <button v-if="canAddFriend(user)" @click.stop="addFriend(user)">{{ $t('common.add') }}</button>
                            </div>
                        </li>
                    </ul>
                    <div v-if="!shouldShowAllUser&& this.sharedSearchState.userSearchResult.length > 5"
                         class="show-all"
                         @click.stop="showAllUser">
                        {{ $t('search.view_all') + this.sharedSearchState.userSearchResult.length }}
                    </div>
                </li>
                <li class="category-item" v-if="sharedSearchState.channelSearchResult.length > 0">
                    <label>{{ $t('common.channel') }}</label>
                    <ul>
                        <li v-for="(channel, index) in toShowChannelList" :key="index">
                            <div class="search-result-item contact" @click.stop="chatToChannel(channel)">
                                <img :src="channel.portrait">
                                <span class="single-line">{{ channel.name }}</span>
                            </div>
                        </li>
                    </ul>
                    <div v-if="!shouldShowAllChannel&& this.sharedSearchState.channelSearchResult.length > 5"
                         class="show-all"
                         @click.stop="showAllChannel">
                        {{ $t('search.view_all') + this.sharedSearchState.channelSearchResult.length }}
                    </div>
                </li>
                <li class="category-item" v-if="sharedSearchState.contactSearchResult.length > 0">
                    <label>{{ $t('common.contact') }}</label>
                    <ul>
                        <li v-for="(contact, index) in toShowContactList" :key="index">
                            <div class="search-result-item contact" @click.stop="chatToContact(contact)">
                                <img :src="contact.portrait">
                                <span class="single-line">{{ contact._displayName }}</span>
                            </div>
                        </li>
                    </ul>
                    <div v-if="!shouldShowAllContact && this.sharedSearchState.contactSearchResult.length > 5"
                         class="show-all"
                         @click.stop="showAllContact">
                        {{ $t('search.view_all') + this.sharedSearchState.contactSearchResult.length }}
                    </div>
                </li>
                <li class="category-item" v-if="sharedSearchState.groupSearchResult.length > 0">
                    <label>{{ $t('contact.group') }}</label>
                    <ul>
                        <li v-for="(group, index) in toShowGroupList" :key="index">
                            <div class="search-result-item group" @click.stop="chatToGroup(group)">
                                <img :src="group.portrait">
                                <span class="single-line">{{ group.remark ? group.remark : group.name }}</span>
                            </div>
                        </li>
                    </ul>
                    <div v-if="!shouldShowAllGroup && this.sharedSearchState.groupSearchResult.length > 5"
                         class="show-all"
                         @click.stop="showAllGroup">
                        {{ $t('search.view_all') + this.sharedSearchState.groupSearchResult.length }}
                    </div>
                </li>
                <li class="category-item" v-if="sharedSearchState.conversationSearchResult.length > 0">
                    <label>{{ '会话' }}</label>
                    <ul>
                        <li v-for="(conv, index) in toShowConversationList" :key="index">
                            <div class="search-result-item group" @click.stop="chatToConversation(conv.conversation)">
                                <img :src="conversationPortrait(conv)">
                                <span class="single-line">{{ conversationDisplayName(conv) }}</span>
                            </div>
                        </li>
                    </ul>
                    <div v-if="!shouldShowAllConversation && this.sharedSearchState.conversationSearchResult.length > 5"
                         class="show-all"
                         @click.stop="showAllConversation">
                        {{ $t('search.view_all') + this.sharedSearchState.conversationSearchResult.length }}
                    </div>
                </li>
                <li class="category-item" v-if="employeeSearchResult.length > 0">
                    <label>组织结构</label>
                    <ul>
                        <li v-for="(employee, index) in toShowOrgEmployeeList" :key="'emp-' + index">
                            <div class="search-result-item contact" @click.stop="chatToEmployee(employee)">
                                <img :src="employeePortrait(employee)">
                                <span class="single-line">{{ employee.name }}</span>
                                <button v-if="canAddEmployee(employee)" @click.stop="addEmployee(employee)">{{ $t('common.add') }}</button>
                            </div>
                        </li>
                    </ul>
                    <div v-if="!shouldShowAllOrgEmployee && employeeSearchResult.length > 4"
                         class="show-all"
                         @click.stop="showAllOrgEmployee">
                        {{ $t('search.view_all') + employeeSearchResult.length }}
                    </div>
                </li>
                <li class="category-item" v-if="messageHitResults.length > 0">
                    <label>聊天记录</label>
                    <ul>
                        <li v-for="(r, index) in toShowMessageHitList" :key="'hit-' + index">
                            <div class="search-result-item hit" @click.stop="onMessageHitClick(r)">
                                <img :src="conversationPortrait(r)">
                                <div class="hit-main">
                                    <span class="single-line hit-name">{{ conversationDisplayName(r) }}</span>
                                    <span class="single-line hit-sub">{{ messageHitSubtitle(r) }}</span>
                                </div>
                            </div>
                        </li>
                    </ul>
                    <div v-if="!shouldShowAllMessageHit && messageHitResults.length > 5"
                         class="show-all"
                         @click.stop="showAllMessageHit">
                        {{ $t('search.view_all') + messageHitResults.length }}
                    </div>
                </li>
                <li class="category-item" v-if="query && query.length && sharedMiscState.isElectron">
                    <label>{{ $t('search.message_history') }}</label>
                    <div class="search-result-item message" @click.stop="showMessageHistoryPage">
                        <p>{{ $t('search.search_message_history') }} </p>
                    </div>
                </li>
                <li class="category-item" v-else-if="isSearchResultEmpty && query && query.length">
                    <label style="padding-bottom: 8px">{{ $t('search.result_empty') }}</label>
                </li>
                <li class="category-item" v-if="showHint && (!query || !query.length)">
                    <label style="padding: 12px 12px; font-size: 14px; color: var(--text-secondary);">搜索内容或用户</label>
                </li>
            </ul>
        </div>
    </section>
</template>

<script>
import store from '../../../store';
import Conversation from '../../../wfc/model/conversation';
import ConversationType from '../../../wfc/model/conversationType';
import FriendRequestView from '../contact/FriendRequestView.vue';
import IpcEventType from '../../../ipcEventType';
import { ipcRenderer } from '../../../platform';
import wfc from '../../../wfc/client/wfc';
import organizationServerApi from '../../../api/organizationServerApi';
import Config from '../../../config';
import { openInAppSubWindow } from '../../util/subWindowNavigator';

const FLOATING_PANEL_MIN_WIDTH = 320;
const FLOATING_PANEL_MIN_HEIGHT = 180;
const FLOATING_PANEL_VIEWPORT_PADDING = 8;
const FLOATING_PANEL_OFFSET_Y = 6;
const FLOATING_PANEL_FALLBACK_TOP = 66;

export default {
    name: 'SearchResultView',
    props: [
        'query',
        'showHint',
    ],
    data() {
        return {
            sharedSearchState: store.state.search,
            sharedMiscState: store.state.misc,
            shouldShowAllUser: false,
            shouldShowAllChannel: false,
            shouldShowAllContact: false,
            shouldShowAllGroup: false,
            shouldShowAllConversation: false,
            shouldShowAllOrgEmployee: false,
            shouldShowAllMessageHit: false,
            employeeSearchResult: [],
            messageHitResults: [],
            rootOrgIds: [],
            floatingStyle: {
                left: '0px',
                top: '0px',
                width: '320px',
                maxHeight: '320px',
                visibility: 'hidden',
            },
        }
    },

    async mounted() {
        // 组织结构服务可能还没登录完成，这里先尽力加载一遍；搜索时还会按需再加载
        await this.loadRootOrgIds();
        this.search(this.query);
        this.bindFloatingEvents()
        this.$nextTick(() => {
            this.updateFloatingPosition()
        })
    },

    beforeUnmount() {
        clearTimeout(this._searchTimer)
        this.unbindFloatingEvents()
        store.setSearchQuery('')
    },

    activated() {
        this.bindFloatingEvents()
        this.$nextTick(() => {
            this.updateFloatingPosition()
        })
    },

    deactivated() {
        this.unbindFloatingEvents()
    },

    watch: {
        // "query":function (val, oldVal){
        //   console.log('searchView query changed:', val, oldVal)
        // }
        // or
        query() {
            console.log('searchView query changed:', this.query)
            clearTimeout(this._searchTimer)
            this._searchTimer = setTimeout(() => {
                this.search(this.query)
            }, 1000)
            this.$nextTick(() => {
                this.updateFloatingPosition()
            })
        },
        showHint() {
            this.$nextTick(() => {
                this.updateFloatingPosition()
            })
        },
        'sharedSearchState.query'() {
            this.$nextTick(() => {
                this.updateFloatingPosition()
            })
        }
    },

    methods: {
        // target（头像/名称）在展示时才按需解析，详见 store.ensureConversationTarget
        conversationPortrait(conv) {
            let target = store.ensureConversationTarget(conv.conversation);
            return target && target.portrait ? target.portrait : Config.DEFAULT_PORTRAIT_URL;
        },
        conversationDisplayName(conv) {
            let target = store.ensureConversationTarget(conv.conversation);
            return target ? target._displayName : '';
        },
        bindFloatingEvents() {
            document.addEventListener('pointerdown', this.onGlobalPointerDown, true)
            window.addEventListener('resize', this.updateFloatingPosition)
            window.addEventListener('scroll', this.updateFloatingPosition, true)
        },
        unbindFloatingEvents() {
            document.removeEventListener('pointerdown', this.onGlobalPointerDown, true)
            window.removeEventListener('resize', this.updateFloatingPosition)
            window.removeEventListener('scroll', this.updateFloatingPosition, true)
        },
        onGlobalPointerDown(e) {
            const panel = this.$refs.floatingPanel
            // Skip if this instance's panel is not in the document
            // (e.g., the parent component is deactivated by <keep-alive>)
            if (!panel || !document.contains(panel)) {
                return
            }
            if (panel.contains(e.target)) {
                return
            }
            const anchorEl = this.getAnchorElement()
            if (anchorEl && anchorEl.contains(e.target)) {
                return
            }
            store.hideSearchView()
        },
        getAnchorElement() {
            if (document.activeElement && document.activeElement.id === 'searchInput') {
                return document.activeElement
            }
            const inputs = Array.from(document.querySelectorAll('#searchInput'))
            if (inputs.length === 0) {
                return null
            }
            const visibleInput = inputs.find((input) => {
                const rect = input.getBoundingClientRect()
                return rect.width > 0 && rect.height > 0
            })
            return visibleInput || inputs[0]
        },
        getMainContentContainerRect() {
            return document.getElementById('main-content-container').getBoundingClientRect()
        },
        buildFloatingStyle({ left, top, width, maxHeight }) {
            return {
                left: `${Math.round(left)}px`,
                top: `${Math.round(top)}px`,
                width: `${Math.round(width)}px`,
                maxHeight: `${Math.round(maxHeight)}px`,
                visibility: 'visible',
            }
        },
        clamp(value, min, max) {
            return Math.min(Math.max(value, min), max)
        },
        getFloatingBounds(anchorRect, contentRect) {
            const top = anchorRect.bottom + FLOATING_PANEL_OFFSET_Y
            const viewportBottom = window.innerHeight - FLOATING_PANEL_VIEWPORT_PADDING
            const containerBottom = contentRect.bottom - FLOATING_PANEL_VIEWPORT_PADDING
            const maxBottom = Math.min(viewportBottom, containerBottom)

            let left = Math.max(anchorRect.left, FLOATING_PANEL_VIEWPORT_PADDING)
            let width = Math.max(FLOATING_PANEL_MIN_WIDTH, anchorRect.width + 40)
            const maxWidth = window.innerWidth - FLOATING_PANEL_VIEWPORT_PADDING * 2

            width = this.clamp(width, FLOATING_PANEL_MIN_WIDTH, maxWidth)
            if (left + width > window.innerWidth - FLOATING_PANEL_VIEWPORT_PADDING) {
                left = window.innerWidth - FLOATING_PANEL_VIEWPORT_PADDING - width
            }

            return {
                left,
                top,
                width,
                maxHeight: Math.max(FLOATING_PANEL_MIN_HEIGHT, maxBottom - top),
            }
        },
        updateFloatingPosition() {
            if ((!this.sharedSearchState.query || !this.sharedSearchState.query.length) && !this.showHint) {
                return
            }
            const anchorEl = this.getAnchorElement()
            const contentRect = this.getMainContentContainerRect()

            if (!anchorEl) {
                const top = Math.max(contentRect.top + FLOATING_PANEL_FALLBACK_TOP, FLOATING_PANEL_FALLBACK_TOP)
                const maxHeight = Math.max(FLOATING_PANEL_MIN_HEIGHT, contentRect.bottom - FLOATING_PANEL_VIEWPORT_PADDING - top)
                this.floatingStyle = this.buildFloatingStyle({
                    left: 12,
                    top,
                    width: FLOATING_PANEL_MIN_WIDTH,
                    maxHeight,
                })
                return
            }

            this.floatingStyle = this.buildFloatingStyle(this.getFloatingBounds(anchorEl.getBoundingClientRect(), contentRect))
        },
        isFriend(userId) {
            return wfc.isMyFriend(userId);
        },
        // 是否显示「添加」：只要还不是好友就显示，机器人（type != 0）也一样；
        // 自己和文件传输助手没有加好友的意义，排除掉
        canAddFriend(user) {
            return !!user
                && user.uid !== Config.FILE_HELPER_ID
                && user.uid !== wfc.getUserId()
                && !this.isFriend(user.uid);
        },
        addFriend(user) {
            if (!this.canAddFriend(user)) {
                return;
            }
            this.$modal.show(
                FriendRequestView,
                {
                    userInfo: user,
                },
                null,
                {
                    name: 'friend-request-modal',
                    width: 600,
                    height: 250,
                    clickToClose: false,
                }, {})
        },
        showAllUser() {
            this.shouldShowAllUser = true;
        },
        showAllChannel() {
            this.shouldShowAllChannel = true;
        },
        showAllContact() {
            this.shouldShowAllContact = true;
        },

        showAllGroup() {
            this.shouldShowAllGroup = true;
        },

        showAllConversation() {
            this.shouldShowAllConversation = true;
        },

        chatToContact(contact) {
            if (this.$router.currentRoute.path !== '/home') {
                this.$router.replace("/home");
            }
            let conversation = new Conversation(ConversationType.Single, contact.uid, 0);
            store.setCurrentConversation(conversation);
            store.hideSearchView();
        },

        chatToChannel(channel) {
            if (this.$router.currentRoute.path !== '/home') {
                this.$router.replace("/home");
            }
            let conversation = new Conversation(ConversationType.Channel, channel.channelId, 0);
            store.setCurrentConversation(conversation);
            store.hideSearchView();
        },

        chatToGroup(group) {
            if (this.$router.currentRoute.path !== '/home') {
                this.$router.replace("/home");
            }
            let conversation = new Conversation(ConversationType.Group, group.target, 0);
            store.setCurrentConversation(conversation);
            store.hideSearchView();
        },

        chatToConversation(conversation) {
            if (this.$router.currentRoute.path !== '/home') {
                this.$router.replace("/home");
            }
            store.setCurrentConversation(conversation);
            store.hideSearchView();
        },

        showMessageHistoryPage() {
            let hash = window.location.hash;
            let url = window.location.origin;
            if (hash) {
                url = window.location.href.replace(hash, '#/message-history');
            } else {
                url += "/message-history"
            }
            ipcRenderer.send(IpcEventType.showMessageHistoryPage, {
                url: url,
            });
            console.log(IpcEventType.showMessageHistoryPage, url)
            store.hideSearchView();
        },

        search(query) {
            store.setSearchQuery(query);
            this.shouldShowAllOrgEmployee = false;
            this.shouldShowAllMessageHit = false;
            this.searchEmployee(query);
            this.searchMessageHits(query);
        },

        /**
         * 通用搜索里的「聊天记录」结果：每个会话命中的消息条数。
         * 命中多条时点击进入该会话的「查找聊天记录」并带入关键词
         * （对齐 wf-enterprise-chat 98344f6c）。
         */
        searchMessageHits(query) {
            if (!query || !query.length) {
                this.messageHitResults = [];
                return;
            }
            try {
                this.messageHitResults = store.searchConversation(query) || [];
            } catch (e) {
                console.error('search message hits error', e);
                this.messageHitResults = [];
            }
        },

        showAllMessageHit() {
            this.shouldShowAllMessageHit = true;
        },

        messageHitSubtitle(r) {
            if (r && r.matchMessage && r.matchMessage.messageContent && r.matchMessage.messageContent.digest) {
                return r.matchMessage.messageContent.digest(r.matchMessage);
            }
            return `${(r && r.matchCount) || 0}条相关聊天记录`;
        },

        onMessageHitClick(r) {
            if (!r || !r.conversation) {
                return;
            }
            // 只命中一条：直接打开会话；命中多条：进该会话的「查找聊天记录」并带入关键词
            if ((r.matchCount || 0) > 1) {
                this.openConversationSearch(r.conversation);
                return;
            }
            this.chatToConversation(r.conversation);
        },

        openConversationSearch(conversation) {
            const keyword = (this.query || '').trim();
            if (this.sharedMiscState.isElectron) {
                let hash = window.location.hash;
                let url = window.location.origin;
                if (hash) {
                    url = window.location.href.replace(hash, '#/conversation-message-history');
                } else {
                    url += '/conversation-message-history';
                }
                ipcRenderer.send(IpcEventType.showConversationMessageHistoryPage, {
                    url,
                    type: conversation.type,
                    target: conversation.target,
                    line: conversation.line,
                    keyword,
                });
            } else {
                openInAppSubWindow(this, '/conversation-search', {
                    type: conversation.type,
                    target: conversation.target,
                    line: conversation.line,
                    keyword,
                });
            }
            store.hideSearchView();
        },

        /**
         * 按需加载根组织：组织结构服务的登录是登录成功后异步发起的，搜索可能比它先到，
         * 挂载时那次请求可能因为没 token 而失败，导致「组织结构」分类一直是空的。
         * 这里每次搜索时兜底加载一次，只在成功时缓存。
         */
        async loadRootOrgIds() {
            if (this.rootOrgIds.length) {
                return this.rootOrgIds;
            }
            if (!organizationServerApi.isServiceAvailable) {
                return this.rootOrgIds;
            }
            try {
                const orgs = await organizationServerApi.getRootOrganization();
                // 可能配置了多个根组织：全局搜索要跨所有根组织找人
                this.rootOrgIds = (orgs || []).map(o => o.id).filter(id => id !== undefined && id !== null);
            } catch (e) {
                console.error('load root organizations failed', e);
            }
            return this.rootOrgIds;
        },

        /**
         * 按需加载根组织：组织结构服务的登录是登录成功后异步发起的，搜索可能比它先到，
         * 挂载时那次请求可能因为没 token 而失败，导致「组织结构」分类一直是空的。
         * 这里每次搜索时兜底加载一次，只在成功时缓存。
         */
        async loadRootOrgIds() {
            if (this.rootOrgIds.length) {
                return this.rootOrgIds;
            }
            if (!organizationServerApi.isServiceAvailable) {
                return this.rootOrgIds;
            }
            try {
                const orgs = await organizationServerApi.getRootOrganization();
                // 可能配置了多个根组织：全局搜索要跨所有根组织找人
                this.rootOrgIds = (orgs || []).map(o => o.id).filter(id => id !== undefined && id !== null);
            } catch (e) {
                console.error('load root organizations failed', e);
            }
            return this.rootOrgIds;
        },

        async searchEmployee(keyword) {
            if (!keyword) {
                this.employeeSearchResult = [];
                return;
            }
            if (!organizationServerApi.isServiceAvailable) {
                return;
            }
            let rootOrgIds = await this.loadRootOrgIds();
            if (!rootOrgIds.length) {
                // 还没登录成功的话，补一次组织结构登录再重试
                try {
                    await organizationServerApi.login();
                } catch (e) {
                    console.error('organizationServer login failed', e);
                }
                rootOrgIds = await this.loadRootOrgIds();
            }
            if (!rootOrgIds.length) {
                this.employeeSearchResult = [];
                return;
            }
            // 遍历所有根组织并合并去重：只搜第一个根组织会在多根部署时漏人
            // （对齐 wf-enterprise-chat 8f658df9）
            const results = await Promise.all(rootOrgIds.map(async orgId => {
                try {
                    return await organizationServerApi.searchEmployee(orgId, keyword);
                } catch (e) {
                    console.error('search employee error, orgId=', orgId, e);
                    return [];
                }
            }));
            const seen = new Set();
            const merged = [];
            results.forEach(list => {
                (list || []).forEach(employee => {
                    const key = employee && (employee.employeeId || employee.id || employee.name);
                    if (!key || seen.has(key)) {
                        return;
                    }
                    seen.add(key);
                    merged.push(employee);
                });
            });
            this.employeeSearchResult = merged;
        },

        showAllOrgEmployee() {
            this.shouldShowAllOrgEmployee = true;
        },

        // 组织结构里的人也能加好友：还不是好友才显示「添加」（排除自己和文件传输助手）
        canAddEmployee(employee) {
            const uid = employee && (employee.employeeId || employee.id);
            return !!uid
                && uid !== wfc.getUserId()
                && uid !== Config.FILE_HELPER_ID
                && !this.isFriend(uid);
        },
        addEmployee(employee) {
            if (!this.canAddEmployee(employee)) {
                return;
            }
            this.addFriend(organizationServerApi.employeeToUserInfo(employee));
        },
        chatToEmployee(employee) {
            let userInfo = organizationServerApi.employeeToUserInfo(employee);
            this.chatToContact(userInfo);
        },
        employeePortrait(employee) {
            return organizationServerApi.employeePortraitUrl(employee);
        }
    },

    computed: {
        toShowUserList() {
            return !this.shouldShowAllUser && this.sharedSearchState.userSearchResult.length > 5 ? this.sharedSearchState.userSearchResult.slice(0, 4) : this.sharedSearchState.userSearchResult;
        },
        toShowChannelList() {
            return !this.shouldShowAllChannel&& this.sharedSearchState.channelSearchResult.length > 5 ? this.sharedSearchState.channelSearchResult.slice(0, 4) : this.sharedSearchState.channelSearchResult;
        },
        toShowContactList() {
            return !this.shouldShowAllContact && this.sharedSearchState.contactSearchResult.length > 5 ? this.sharedSearchState.contactSearchResult.slice(0, 4) : this.sharedSearchState.contactSearchResult;
        },
        toShowGroupList() {
            return !this.shouldShowAllGroup && this.sharedSearchState.groupSearchResult.length > 5 ? this.sharedSearchState.groupSearchResult.slice(0, 4) : this.sharedSearchState.groupSearchResult;
        },
        toShowConversationList() {
            return !this.shouldShowAllConversation && this.sharedSearchState.conversationSearchResult.length > 5 ? this.sharedSearchState.conversationSearchResult.slice(0, 4) : this.sharedSearchState.conversationSearchResult;
        },
        toShowOrgEmployeeList() {
            return !this.shouldShowAllOrgEmployee && this.employeeSearchResult.length > 4 ? this.employeeSearchResult.slice(0, 4) : this.employeeSearchResult;
        },
        toShowMessageHitList() {
            return !this.shouldShowAllMessageHit && this.messageHitResults.length > 5 ? this.messageHitResults.slice(0, 4) : this.messageHitResults;
        },
        isSearchResultEmpty() {
            return this.sharedSearchState.userSearchResult.length === 0
                && this.sharedSearchState.channelSearchResult.length === 0
                && this.sharedSearchState.contactSearchResult.length === 0
                && this.sharedSearchState.groupSearchResult.length === 0
                && this.sharedSearchState.conversationSearchResult.length === 0
                && this.employeeSearchResult.length === 0;
        }
    },

}
</script>

<style lang="css" scoped>

.search-result-floating {
    position: fixed;
    z-index: 9999;
    overflow: auto;
    border-radius: var(--radius-lg);
    box-shadow: 0 12px 40px rgba(0, 0, 0, 0.18), 0 2px 10px rgba(0, 0, 0, 0.08);
    border: 1px solid var(--border-primary);
    background-color: var(--background-primary);
}

.search-result-floating ul {
    list-style: none;
    background-color: var(--background-primary);
}


.category-item label {
    color: var(--text-hint);
    display: block;
    padding-top: 8px;
    padding-bottom: 2px;
    margin-left: 12px;
    font-size: var(--font-size-sm);
    border-bottom: 1px solid var(--border-secondary);
}

.search-result-item {
    background-color: var(--background-primary);
    padding: 8px 12px;
}

.search-result-item:hover {
    background-color: var(--background-item-hover);
}

.search-result-item:active {
    background-color: var(--border-strong);
}

.search-result-item.contact {
    width: 100%;
    display: flex;
    align-items: center;
}

.search-result-item.contact img {
    width: 34px;
    height: 34px;
    border-radius: var(--default-portrait-border-radius);
}

.search-result-item.contact span {
    font-size: var(--font-size-base);
    padding-left: 8px;
}

.search-result-item.contact button {
    margin-left: auto;
    padding: 3px 8px;
    border-radius: var(--radius-sm);
    border: 1px solid var(--border-primary);
    outline: none;
}

.search-result-item.contact button:active {
    background: var(--background-item-placeholder);
}

.search-result-item.group {
    width: 100%;
    display: flex;
    align-items: center;
}

.search-result-item.group img {
    width: 34px;
    height: 34px;
    border-radius: var(--default-portrait-border-radius);
}

.search-result-item.group span {
    font-size: var(--font-size-base);
    padding-left: 8px;
}

.search-result-item.message {
    height: 54px;
    display: flex;
    align-items: center;
    font-size: var(--font-size-sm);
}

.search-result-item.hit {
    width: 100%;
    display: flex;
    align-items: center;
}

.search-result-item.hit img {
    width: 34px;
    height: 34px;
    border-radius: var(--default-portrait-border-radius);
    flex-shrink: 0;
}

.search-result-item.hit .hit-main {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
    padding-left: 8px;
}

.search-result-item.hit .hit-name {
    font-size: var(--font-size-base);
}

.search-result-item.hit .hit-sub {
    font-size: var(--font-size-xs);
    color: var(--text-hint);
}

.show-all {
    padding: 8px 12px;
    color: var(--text-link);
    font-size: var(--font-size-xs);
}
.show-all:hover {
    background-color: var(--background-item-hover);
}

</style>
