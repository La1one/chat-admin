<template>
    <el-card class="main-card">
        <div class="title">{{ this.$route.name }}</div>
        <div class="operation-container">
            <el-tabs v-model="activeName" @tab-click="handleClick" style="width: 100%">
                <el-tab-pane label="发布公告" name="publish">
                    <el-form ref="noticeFrom" :model="noticeFrom" label-width="80px" :rules="rules">
                        <el-form-item label="公告标题" prop="title">
                            <el-input v-model="noticeFrom.title" style="width: 260px"
                                      placeholder="请输入公告标题"
                                      maxlength="30" show-word-limit size="small"></el-input>
                        </el-form-item>
                        <el-form-item label="即时推送" prop="instantPush">
                            <el-switch v-model="noticeFrom.instantPush"></el-switch>
                        </el-form-item>
                        <el-form-item label="公告内容" prop="content">
                            <div>
                                <Editor ref="editor"
                                        @listenContent="listenContent"
                                        :parentContent="parentContent"/>
                            </div>
                        </el-form-item>
                        <el-form-item>
                            <div style="float: right;margin-right: 10%">
                                <el-button type="info" @click="reset">重置</el-button>
                                <el-button type="warning" @click="saveDraft">保存草稿</el-button>
                                <el-button type="primary" @click="publish">发布公告</el-button>
                            </div>
                        </el-form-item>
                    </el-form>
                </el-tab-pane>
                <el-tab-pane label="草稿箱" name="draft">
                    <div style="width: 100%;">
                        <div style="text-align: right">
                            <el-button size="small" style="float: left" icon="el-icon-refresh-right" @click="draftList">
                                刷新
                            </el-button>
                            <el-input
                                    v-model="draftTitle"
                                    prefix-icon="el-icon-search"
                                    size="small"
                                    placeholder="请输入标题"
                                    style="width: 200px"
                                    @keyup.enter.native="searchDraft"/>
                            <el-button type="primary" size="small" icon="el-icon-search" style="margin-left: 1rem"
                                       @click="searchDraft">
                                搜索
                            </el-button>
                        </div>

                        <el-divider></el-divider>
                        <div style="display: flex;flex-direction: row;flex-wrap: wrap;margin-left:6%">
                            <el-card class="box-card" v-for="item in draftAnnouncement" shadow="always" :key="item.id">
                                <div slot="header" class="clearfix">
                                    <span style="font-weight: bold">{{item.title}}</span>
                                    <el-button style="float: right; padding: 3px 0;" type="text" @click="edit(item)">
                                        <i class="el-icon-edit"></i> 编辑
                                    </el-button>
                                    <el-button style="float: right; padding: 3px 0;color: #d90000;margin-right: 10px"
                                               type="text" @click="deleteNotice(item.id)">
                                        <i class="el-icon-delete"></i> 删除
                                    </el-button>
                                </div>
                                <div class="text item">
                                    <span v-html="item.content"></span>
                                </div>
                                <div>
                                </div>
                                <div class="bottom">
                                    <div class="time">
                                        <span>
                                        <el-tag v-if="item.instantPush==1">即时</el-tag>
                                        <el-tag type="info" v-else>非即时</el-tag>
                                    </span>
                                        更新时间：{{ item.updateTime }}
                                    </div>
                                </div>
                            </el-card>
                        </div>
                    </div>
                    <el-pagination
                            class="pagination-container"
                            background
                            @size-change="sizeChange"
                            @current-change="currentChange"
                            :current-page="draftCurrent"
                            :page-size="draftSize"
                            :total="draftCount"
                            :page-sizes="[6, 12,24]"
                            layout="total, sizes, prev, pager, next, jumper"/>
                </el-tab-pane>
                <el-tab-pane label="已发布" name="history">
                    <div style="width: 100%;">
                        <div style="text-align: right">
                            <el-button size="small" style="float: left" icon="el-icon-refresh-right"
                                       @click="publishNotice">
                                刷新
                            </el-button>
                            <el-date-picker
                                    v-model="publishDate"
                                    align="right"
                                    type="date"
                                    size="small"
                                    placeholder="选择日期"
                                    value-format="yyyy-MM-dd"
                                    style="width: 200px;margin-right: 1rem"
                                    :picker-options="pickerOptions">
                            </el-date-picker>
                            <el-input
                                    v-model="publisTitle"
                                    prefix-icon="el-icon-search"
                                    size="small"
                                    placeholder="请输入标题"
                                    style="width: 200px"
                                    @keyup.enter.native="searchPublish"/>
                            <el-button type="primary" size="small" icon="el-icon-search" style="margin-left: 1rem"
                                       @click="searchPublish">
                                搜索
                            </el-button>
                        </div>
                        <el-divider></el-divider>

                        <el-collapse accordion>
                            <el-collapse-item v-for="item in publishAnnouncement" :key="item.id">
                                <template slot="title">
                                    {{item.title}}

                                    <div style="position: absolute;right: 120px;font-size: 13px;color: #999999">
                                           <span style="margin-right:10px">
                                        <el-tag v-if="item.instantPush==1">即时</el-tag>
                                        <el-tag type="info" v-else>非即时</el-tag>
                                    </span>
                                        发布日期：{{item.updateTime}}
                                    </div>
                                </template>
                                <div v-html="item.content"></div>
                                <div style="text-align: right">
                                    <el-button type="text" @click="edit(item)">编辑</el-button>
                                    <el-button type="text" style="color: #d90000" @click="deleteNotice(item.id)">删除
                                    </el-button>
                                </div>
                            </el-collapse-item>
                        </el-collapse>
                    </div>
                    <el-pagination
                            class="pagination-container"
                            background
                            @size-change="publishSizeChange"
                            @current-change="publishCurrentChange"
                            :current-page="publishCurrent"
                            :page-size="publishSize"
                            :total="publishCount"
                            :page-sizes="[10, 20]"
                            layout="total, sizes, prev, pager, next, jumper"/>
                </el-tab-pane>
            </el-tabs>

        </div>

    </el-card>
</template>

<script>
    import Editor from "../../components/Editor";

    export default {
        name: "Notice",
        components: {
            Editor
        },
        created() {
            this.draftList();
            this.publishNotice()
        },
        data() {
            return {
                throttling: true,
                loading: false,
                parentContent: "请输入公告内容",
                noticeFrom: {
                    title: null,
                    instantPush: false,
                    content: null,
                    status: null,
                },
                publishDate: null,
                activeName: 'publish',
                draftAnnouncement: [],
                publishAnnouncement: [],
                draftTitle: "",
                publisTitle: "",
                status: 2,
                publishCurrent: 1,
                draftCurrent: 1,
                publishSize: 10,
                draftSize: 6,
                draftCount: 0,
                publishCount: 0,
                rules: {
                    title: [
                        {required: true, message: '标题不能为空', trigger: 'blur'},
                        {min: 1, max: 30, message: '长度在 1 到 30 个字符', trigger: 'blur'}
                    ],
                    content: [
                        {required: true, message: '公告内容不能为空', trigger: 'blur'}
                    ]
                },
                pickerOptions: {
                    disabledDate(time) {
                        return time.getTime() > Date.now();
                    },
                    shortcuts: [{
                        text: '今天',
                        onClick(picker) {
                            picker.$emit('pick', new Date());
                        }
                    }, {
                        text: '昨天',
                        onClick(picker) {
                            const date = new Date();
                            date.setTime(date.getTime() - 3600 * 1000 * 24);
                            picker.$emit('pick', date);
                        }
                    }, {
                        text: '一周前',
                        onClick(picker) {
                            const date = new Date();
                            date.setTime(date.getTime() - 3600 * 1000 * 24 * 7);
                            picker.$emit('pick', date);
                        }
                    }]
                },
            };
        },
        methods: {
            draftList() {
                this.loading = true;
                this.axios
                    .get('/api/admin/draft/announcement', {
                        params: {
                            currentPage: this.draftCurrent,
                            size: this.draftSize,
                            title: this.draftTitle,
                            status: this.status
                        }
                    })
                    .then(({data}) => {
                        this.draftAnnouncement = data.data;
                        this.draftCount = data.total;
                        this.loading = false
                    })
            },
            publishNotice() {
                this.loading = true;
                this.axios
                    .get('/api/admin/publish/announcement', {
                        params: {
                            currentPage: this.publishCurrent,
                            size: this.publishSize,
                            title: this.publisTitle,
                            publishDate: this.publishDate
                        }
                    })
                    .then(({data}) => {
                        this.publishAnnouncement = data.data;
                        this.publishCount = data.total;
                        this.loading = false
                    })
            },
            searchDraft() {
                this.draftCurrent = 1;
                this.draftList()
            },
            searchPublish() {
                this.publishCurrent = 1;
                this.publishNotice()
            },
            publish() {
                this.$refs.noticeFrom.validate((valid) => {
                    if (valid) {
                        if (this.throttling == true) {
                            this.throttling = false;
                            this.noticeFrom.status = 1;
                            this.noticeFrom.instantPush = this.noticeFrom.instantPush ? 1 : 0;
                            this.axios({
                                method: "post",
                                url: "/api/admin/save/announcement",
                                data: this.noticeFrom
                            }).then(({data}) => {
                                if (data.code === 20000) {
                                    this.reset();
                                    this.throttling = true;
                                    this.$message.success("发布成功");
                                    this.publishNotice();
                                    this.searchDraft()
                                } else {
                                    this.throttling = true;
                                    this.$message.error("发布失败")
                                }
                            })
                        }
                    }
                });
            },
            saveDraft() {
                this.$refs.noticeFrom.validate((valid) => {
                    if (valid) {
                        if (this.throttling == true) {
                            this.throttling = false;
                            this.noticeFrom.instantPush = this.noticeFrom.instantPush ? 1 : 0;
                            this.noticeFrom.status = 2;
                            this.axios({
                                method: "post",
                                url: "/api/admin/save/announcement",
                                data: this.noticeFrom
                            }).then(({data}) => {
                                if (data.code === 20000) {
                                    this.reset();
                                    this.throttling = true;
                                    this.$message.success("已保存草稿");
                                    this.publishNotice();
                                    this.searchDraft()
                                } else {
                                    this.throttling = true;
                                    this.$message.error("保存草稿失败")
                                }
                            })
                        }
                    }
                });

            },
            edit(item) {
                this.noticeFrom = item;
                this.noticeFrom.instantPush = item.instantPush === 1
                this.$refs.editor.setContent(item.content);
                this.activeName = 'publish'
            },
            deleteNotice(id) {
                this.axios({
                    method: "delete",
                    url: `/api/admin/deleteAnnouncement/${id}`,
                }).then(({data}) => {
                    if (data.code === 20000) {
                        this.reset();
                        this.throttling = true;
                        this.$message.success(data.message || "删除成功");
                        this.publishNotice();
                        this.searchDraft()
                    } else {
                        this.throttling = true;
                        this.$message.error(data.message || "删除失败")
                    }
                })
            },
            reset() {
                this.$refs.editor.reset();
                this.noticeFrom = {
                    title: null,
                    instantPush: null,
                    content: null,
                }
            },
            publishSizeChange(size) {
                this.publishSize = size
                this.draftList()
            },
            publishCurrentChange(current) {
                this.publishCurrent = current;
                this.$store.commit('updatePublishNoticeState', current)
                this.publishNotice()
            },
            sizeChange(size) {
                this.draftSize = size
                this.draftList()
            },
            currentChange(current) {
                this.draftCurrent = current;
                this.$store.commit('updateDraftNoticeState', current)
                this.draftList()
            },
            listenContent(content) {
                this.noticeFrom.content = content
            },
            handleClick(tab, event) {
            }
        }
    }
</script>

<style scoped>
    .text {
        font-size: 14px;
    }

    .item {
        word-wrap: break-word;
        word-break: break-all;
        overflow: hidden; /*这个参数根据需求来决定要不要*/
        width: 100%;
        margin-bottom: 18px;
    }

    .clearfix:before,
    .clearfix:after {
        display: table;
        content: "";
    }

    .clearfix:after {
        clear: both
    }

    .box-card {
        position: relative;
        box-shadow: #e7e7e7 0 0 10px;
        margin: 5px;
        word-wrap: break-word;
        word-break: break-all;
        overflow: hidden; /*这个参数根据需求来决定要不要*/
        width: 350px;
        height: 280px;
    }

    .time {
        font-size: 13px;
        color: #999;
    }

    .bottom {
        position: absolute;
        bottom: 8px;
        right: 20px;
        line-height: 12px;
    }

</style>
