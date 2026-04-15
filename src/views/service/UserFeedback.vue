<template>
    <el-card class="main-card">
        <div class="title">{{ this.$route.name }}</div>
        <div class="operation-container">
            <div style="margin-left: auto">
                <el-select v-model="status" placeholder="请选择状态" size="small" clearable>
                    <el-option
                            v-for="item in options"
                            :key="item.value"
                            :label="item.label"
                            :value="item.value">
                    </el-option>
                </el-select>
                <el-select v-model="type" size="small" clearable placeholder="请选择反馈类型" style="margin-left: 1rem">
                    <el-option
                            v-for="item in feedbackTypeOptions"
                            :key="item.id"
                            :label="item.name"
                            :value="item.id">
                    </el-option>
                </el-select>
                <el-input
                        clearable
                        v-model="keywords"
                        prefix-icon="el-icon-search"
                        size="small"
                        placeholder="请输入反馈用户"
                        style="width: 200px;margin-left: 1rem"
                        @keyup.enter.native="searchFeedback"/>
                <el-button type="primary" size="small" icon="el-icon-search" style="margin-left: 1rem"
                           @click="searchFeedback">
                    搜索
                </el-button>
            </div>
        </div>
        <el-table
                v-loading="loading"
                :data="feedbackData"
                style="width: 100%"
                :row-class-name="tableRowClassName">
            <el-table-column
                    prop="username"
                    align='center'
                    :show-overflow-tooltip="true"
                    label="反馈用户"
            >
            </el-table-column>
            <el-table-column
                    prop="feedbackType"
                    align='center'
                    :show-overflow-tooltip="true"
                    label="反馈类型"
            >
            </el-table-column>
            <el-table-column
                    prop="content"
                    align='center'
                    :show-overflow-tooltip="true"
                    label="反馈内容"
            >
            </el-table-column>
            <el-table-column
                    align='center'
                    label="举证图片">
                <template slot-scope="scope">
                    <div class="demo-image__preview">
                        <el-image
                                style="width: 30px; height: 30px"
                                :src="srcList(scope.row.feedbackImageUrl)!=null?srcList(scope.row.feedbackImageUrl)[0]:null"
                                :preview-src-list="srcList(scope.row.feedbackImageUrl)">
                            <div slot="error" class="image-slot">
                                <i class="el-icon-picture-outline"></i>
                            </div>
                        </el-image>
                    </div>
                </template>
            </el-table-column>
            <el-table-column
                    align='center'
                    label="处理状态">
                <template slot-scope="scope">
                    <div>
                        <el-tag type="success" v-if="scope.row.status==0">待处理</el-tag>
                        <el-tag type="warning" v-else-if="scope.row.status==1">处理中</el-tag>
                        <el-tag type="info" v-else-if="scope.row.status==2">已处理</el-tag>
                        <el-tag type="danger" v-else-if="scope.row.status==3">已拒绝</el-tag>
                        <el-tag type="danger" v-else>异常</el-tag>
                    </div>
                </template>
            </el-table-column>
            <el-table-column
                    align='center'
                    :show-overflow-tooltip="true"
                    prop="processorsName"
                    label="处理人">
                <template slot-scope="scope">
                    <div>
                        <el-tag type="info" v-if="scope.row.processorsName==null">无处理人</el-tag>
                        <span v-else>{{scope.row.processorsName}}</span>
                    </div>
                </template>
            </el-table-column>
            <el-table-column
                    align='center'
                    :show-overflow-tooltip="true"
                    prop="createTime"
                    sortable
                    label="反馈时间">
            </el-table-column>
            <el-table-column
                    align='center'
                    :show-overflow-tooltip="true"
                    sortable
                    prop="updateTime"
                    label="更新时间">
            </el-table-column>
            <el-table-column
                    align='center'
                    fixed="right"
                    label="操作"
                    width="100">
                <template slot-scope="scope">
                    <el-button @click="handleClick(scope.row)" v-if="scope.row.status===0" type="text" size="small"><i class="el-icon-finished"></i> 去处理</el-button>
                    <el-button @click="complete(scope.row.id,scope.row.username)" v-else-if="scope.row.status===1" type="text" size="small"><i class="el-icon-check"></i> 完成</el-button>
                    <el-button @click="reason(scope.row.id)" v-else-if="scope.row.status===3" type="text" size="small"><i class="el-icon-view"></i> 查看缘由</el-button>
                    <div v-else>
                        <el-button type="text" size="small" slot="reference" @click="deleteUserFeedback(scope.row)"><i class="el-icon-delete"></i> 删除</el-button>
                    </div>
                </template>
            </el-table-column>
        </el-table>
        <el-pagination
                class="pagination-container"
                background
                @size-change="sizeChange"
                @current-change="currentChange"
                :current-page="current"
                :page-size="size"
                :total="count"
                :page-sizes="[10, 20]"
                layout="total, sizes, prev, pager, next, jumper"/>

        <el-dialog
                title="提示"
                :visible.sync="processVisible"
                width="40%"
                center>
            <div style="height: 300px">
                <div style="height: 40%;width: 100%">
                    <el-scrollbar style="height: 100%" wrap-style="overflow-x:hidden;">
                        <span style="font-weight: bold;font-size: 15px">反馈内容：</span>
                        <span style="font-size: 14px;color: #8a8a8a" v-html="processRow.content"></span>
                    </el-scrollbar>

                </div>
                <el-divider></el-divider>
                <div style="height: 60%;width: 100%">
                    <el-scrollbar style="height: 100%" wrap-style="overflow-x:hidden;">
                        <div style="font-weight: bold;font-size: 15px">反馈图片：</div>
                        <div>
                            <el-image style="width: 100px;height: 100px;margin: 5px;cursor: pointer" :src="imgSrc"
                                      v-for="(imgSrc,index) in srcList(processRow.feedbackImageUrl)"
                                      :key="index"
                                      :preview-src-list="Array(imgSrc)">
                                <div slot="error" class="image-slot">
                                    <i class="el-icon-picture-outline"></i>
                                </div>
                            </el-image>
                            <div v-if="srcList(processRow.feedbackImageUrl) == null">
                                <div style="display:flex;justify-content: center;align-items: center;
                           font-size: 2em;margin-top: 50px">无反馈图片
                                </div>

                            </div>
                        </div>
                    </el-scrollbar>
                </div>
            </div>
            <span slot="footer" class="dialog-footer">
    <el-button @click="refuse(processRow.id)" type="danger">拒绝受理</el-button>
    <el-button type="primary" @click="accept(processRow.id)">受 理</el-button>
  </span>
        </el-dialog>

        <el-dialog
                title="缘由内容"
                :visible.sync="reasonView"
                width="30%"
                center>
            <span style="font-weight: bold">缘由：</span><span>{{reasonContent}}</span>
            <span slot="footer" class="dialog-footer">
    <el-button type="primary" @click="reasonView = false">关 闭</el-button>
  </span>
        </el-dialog>
    </el-card>
</template>

<script>
    export default {
        name: "UserFeedback",
        data() {
            return {
                reasonContent:null,
                reasonView: false,
                processRow: {},
                processVisible: false,
                loading: true,
                keywords: null,
                current: 1,
                size: 10,
                count: 0,
                feedbackData: [],
                type: null,
                feedbackTypeOptions: [],
                status: '',
                options: [{
                    value: '0',
                    label: '待处理'
                }, {
                    value: '1',
                    label: '处理中'
                }, {
                    value: '2',
                    label: '已完成'
                }, {
                    value: '3',
                    label: '已拒绝'
                }, {
                    value: '4',
                    label: '异常'
                }],
            }
        },
        created() {
            this.current = this.$store.state.pageState.feedback;
            this.feedbackList();
            this.feedbackTypeList()
        },
        methods: {
            feedbackList() {
                this.axios
                    .get('/api/admin/feedback/list', {
                        params: {
                            currentPage: this.current,
                            size: this.size,
                            keywords: this.keywords,
                            type: this.type,
                            status: this.status
                        }
                    })
                    .then(({data}) => {
                        this.feedbackData = data.data;
                        this.count = data.total;
                        this.loading = false
                    })
            },
            feedbackTypeList() {
                this.axios
                    .get('/api/users/feedbackType')
                    .then(({data}) => {
                        this.feedbackTypeOptions = data.data;
                    })
            },
            searchFeedback() {
                this.current = 1;
                this.feedbackList()
            },
            sizeChange(size) {
                this.size = size;
                this.feedbackList()
            },
            currentChange(current) {
                this.current = current;
                this.$store.commit('updateFeedbackPageState', current);
                this.feedbackList()
            },
            srcList(str) {
                return str != null ? str.split(",") : null
            },
            refuse(feedbackId) {
                this.$prompt('请输入您的拒绝理由', '拒绝理由', {
                    confirmButtonText: '确定',
                    cancelButtonText: '取消',
                    closeOnClickModal: false,
                    inputValidator: (value) => {
                        if (!value) {
                            return '输入不能为空';
                        }
                        if (value.length > 100) {
                            return '字数不能大于100'
                        }
                    },
                }).then(({value}) => {
                    this.axios({
                        method: "put",
                        url: `api/admin/feedback/refuseAccept/${feedbackId}`,
                        params: {
                            refuseReason: value
                        }
                    }).then(({data}) => {
                        if (data.code === 20000) {
                            this.feedbackList();
                            this.$message.success(data.message || "已拒绝受理");
                            this.processVisible = false;
                        }
                    });
                }).catch(() => {

                });

            },
            accept(feedbackId) {
                this.axios({
                    method: "put",
                    url: `api/admin/feedback/statusChanges/${feedbackId}`,
                    params: {
                        status: 1
                    }
                }).then(({data}) => {
                    if (data.code === 20000) {
                        this.feedbackList();
                        this.$message.success(data.message || "已受理");
                        this.processVisible = false;
                    }
                });
            },
            handleClick(row) {
                this.processVisible = true;
                this.processRow = row
            },
            complete(feedbackId, username) {
                this.$confirm(`请再次确认是否已完成用户 ${username} 的反馈`, '提示', {
                    confirmButtonText: '确定',
                    cancelButtonText: '取消',
                    type: 'warning'
                }).then(() => {
                    this.axios({
                        method: "put",
                        url: `api/admin/feedback/statusChanges/${feedbackId}`,
                        params: {
                            status: 2
                        }
                    }).then(({data}) => {
                        if (data.code === 20000) {
                            this.feedbackList();
                            this.$message.success(data.message || "操作成功");
                            this.processVisible = false;
                        }
                    });
                }).catch(() => {
                });
            },
            deleteUserFeedback(row){
                this.$confirm(`此操作将永久删除 ${row.username} 的反馈, 是否继续?`, '删除提示', {
                    confirmButtonText: '确定',
                    cancelButtonText: '取消',
                    type: 'warning'
                }).then(() => {
                    this.axios({
                        method:"delete",
                        url:`/api/admin/userFeedback/${row.id}`,
                    }).then(({data})=>{
                        if (data.code===20000){
                            this.feedbackList();
                            this.$message.success(data.message || "删除成功")
                        }else{
                            this.$message.error(data.message || "删除失败")
                        }
                    })
                }).catch(() => {

                });

            },
            reason(feedbackId) {
                this.axios({
                    method: "get",
                    url: `api/admin/feedback/reason/${feedbackId}`
                }).then(({data}) => {
                    this.reasonContent = data.message;
                    this.reasonView = true;
                })
            },
            tableRowClassName({row, rowIndex}) {
                if (row.status === 0) {
                    return 'pending-row';
                } else if (row.status === 1) {
                    return 'processing-row';
                } else if (row.status === 2) {
                    return 'processed-row';
                } else if (row.status === 3) {
                    return 'reject-row';
                } else {
                    return 'abnormal-row';
                }
                return '';
            }
        }
    }
</script>

<style scoped>
    /deep/ .el-table .pending-row {
        background: rgba(150, 220, 100, 0.2);
    }

    /deep/ .el-table .processing-row {
        background: rgba(255, 235, 181, 0.4);
    }

    /deep/ .el-table .processed-row {
        background: rgba(180, 200, 240, 0.3);
    }

    /deep/ .el-table .reject-row {
        background: rgba(255, 192, 203, 0.4);
    }

    /deep/ .el-table .abnormal-row {
        background: rgba(255, 0, 0, 0.4);
    }

</style>
