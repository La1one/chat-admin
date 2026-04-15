<template>
    <el-card class="main-card">
        <div class="title">{{ this.$route.name }}</div>
        <div class="operation-container">
            <div style="margin-left: auto">
                <el-input
                        clearable
                        v-model="keywords"
                        prefix-icon="el-icon-search"
                        size="small"
                        placeholder="请输入群聊名称"
                        style="width: 200px;margin-left: 1rem"
                        @keyup.enter.native="searchChatGroup"/>
                <el-button type="primary" size="small" icon="el-icon-search" style="margin-left: 1rem"
                           @click="searchChatGroup">
                    搜索
                </el-button>
            </div>
        </div>
        <el-table
                v-loading="loading"
                :data="groupChatData"
                style="width: 100%"
                >
            <el-table-column
                    prop="id"
                    align='center'
                    label="群聊id"
            >
            </el-table-column>
            <el-table-column
                    prop="groupAvatar"
                    align='center'
                    label="群头像">
                <template slot-scope="scope">
                    <el-image
                            style="width: 50px; height: 50px"
                            :src="scope.row.groupAvatar"
                            :preview-src-list="[scope.row.groupAvatar]">
                    </el-image>
                </template>
            </el-table-column>
            <el-table-column
                    prop="groupName"
                    align='center'
                    label="群聊名称"
            >
            </el-table-column>
            <el-table-column
                    prop="createUserName"
                    align='center'
                    label="群主昵称"
            >
            </el-table-column>
            <el-table-column
                    prop="groupCount"
                    align='center'
                    label="群聊人数"
            >
            </el-table-column>
            <el-table-column
                    align='center'
                    label="状态">
                <template slot-scope="scope">
                    <div>
                        <el-tag type="success" v-if="scope.row.status==0">使用中</el-tag>
                        <el-tag type="danger" v-else>解散或被封禁</el-tag>
                    </div>
                </template>
            </el-table-column>
            <el-table-column
                    align='center'
                    :show-overflow-tooltip="true"
                    prop="createTime"
                    sortable
                    label="创建时间">
            </el-table-column>
            <el-table-column
                    align='center'
                    fixed="right"
                    label="操作"
                    width="100">
                <template slot-scope="scope">
                    <el-button type="text" v-if="scope.row.status!==1" @click="banned(scope.row.id)">
                        <span style="color: #ff005a">封禁</span></el-button>
                    <el-button type="text" v-else>- -</el-button>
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
    </el-card>
</template>

<script>
    export default {
        name: "ChatGroup",
        data(){
            return{
                loading:false,
                keywords:null,
                current: 1,
                size: 10,
                count: 0,
                groupChatData:[]
            }
        },
        created() {
            this.current = this.$store.state.pageState.groupChatList;
            this.searchChatGroup();
        },
        methods:{
            searchChatGroup(){
                this.axios
                    .get('/api/admin/groupChat', {
                        params: {
                            currentPage: this.current,
                            size: this.size,
                            keywords: this.keywords,
                        }
                    }).then(({data}) => {
                        this.groupChatData = data.data;
                        this.count = data.total;
                        this.loading = false
                    }).catch(()=>{

                })
            },
            banned(id){
                this.$confirm(`确认后将解散该群聊并无法进行恢复，请进行确认！`, '删除提示', {
                    confirmButtonText: '确定',
                    cancelButtonText: '取消',
                    type: 'warning'
                }).then(() => {
                    this.axios.put(`/api/admin/operateStatus/${id}/1`)
                        .then(({data}) => {
                            if (data.flag){
                                this.$message.success(data.message || "操作成功");
                                this.searchChatGroup()
                            }else{
                                this.$message.error(data.message || "操作失败");
                            }
                        }).catch(()=>{

                    })
                }).catch(() => {
                });

            },
            sizeChange(size) {
                this.size = size;
                this.searchChatGroup()
            },
            currentChange(current) {
                this.current = current;
                this.$store.commit('updateGroupChatListPageState', current);
                this.searchChatGroup()
            },
        }
    }
</script>

<style scoped>

</style>
