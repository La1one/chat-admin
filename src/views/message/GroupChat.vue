<template>
    <el-card class="main-card">
        <div class="title">{{ this.$route.name }}</div>
        <div class="operation-container">
            <div style="margin-left: auto">
                <el-date-picker
                        v-model="createTime"
                        align="right"
                        size="small"
                        style="margin-right: 1rem"
                        type="date"
                        value-format="yyyy-MM-dd HH:mm:ss"
                        placeholder="选择日期"
                        :picker-options="pickerOptions">
                </el-date-picker>
                <el-input placeholder="请输入群名称" v-model="groupChatName" clearable size="small" style="width: 200px"></el-input>
                <el-button type="primary" size="small" icon="el-icon-search" style="margin-left: 1rem" @click="searchChat">
                    搜索
                </el-button>
            </div>
        </div>
        <el-table
                v-loading="loading"
                :data="chatData"
                style="width: 100%">
            <el-table-column  align="center" fixed prop="id" label="ID"></el-table-column>
            <el-table-column  align="center" prop="groupChatName" label="群名称"></el-table-column>
            <el-table-column  align="center" prop="senderName" label="发送人"></el-table-column>
            <el-table-column
                    align="center"
                    prop="content"
                    label="内容"
            >
            </el-table-column>
            <el-table-column  align="center" prop="createTime" label="发送时间"  sortable></el-table-column>
            <el-table-column
                    fixed="right"
                    align="center"
                    label="操作"
                    width="100px"
            >
                <template slot-scope="scope">
                    <el-button @click="contentDetails(scope.row)" type="text" size="small"><i class="el-icon-view"/> 查看详情</el-button>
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
                :title="title"
                :visible.sync="viewContentShow"
                width="50%"
                :before-close="handleClose"
                center>
            <div style="font-weight: bold;margin-bottom: 15px">聊天内容：</div>
            <div style="height: 300px" class="chatContent">
                <el-scrollbar style="height: 100%" wrap-style="overflow-x:hidden;">
                    <div v-html="messageContent" ></div>
                </el-scrollbar>

            </div>

            <span slot="footer" class="dialog-footer">
    <el-button @click="viewContentShow = false">关 闭</el-button>
  </span>
        </el-dialog>
    </el-card>
</template>

<script>
    export default {
        name: "GroupChat",
        created() {
            this.current = this.$store.state.pageState.groupChat;
            this.listGroupChat()
        },
        data() {
            return {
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
                loading:true,
                createTime:null,
                messageType:null,
                chatData:[],
                groupChatName: null,
                chatContentVerify:null,
                messageContent:null,
                viewContentShow:false,
                title:'',
                current: 1,
                size: 10,
                count: 0
            }
        },
        methods: {
            listGroupChat() {
                this.loading = true
                this.axios({
                    method:"get",
                    url:"api/admin/groupChatStorage",
                    params:{
                        createTime:this.createTime,
                        groupChatName:this.groupChatName,
                        currentPage:this.current,
                        size:this.size
                    }
                }).then(({data})=>{
                    this.chatData = data.data;
                    this.count = data.total;
                    this.loading = false
                })
            },
            searchChat(){
                this.current = 1;
                this.listGroupChat()
            },
            contentDetails(groupChatStorage) {

                if (this.chatContentVerify===null){
                    this.$prompt('请输入登入密码', '密码校验', {
                        confirmButtonText: '确定',
                        cancelButtonText: '取消',
                    }).then(({ value }) => {
                        this.axios({
                            method:"GET",
                            url:"/api/admin/viewContent/group",
                            params:{
                                password:value,
                                id:groupChatStorage.id
                            }
                        }).then(({data})=>{
                            if (data.code===20000){
                                this.messageContent = data.message;
                                this.title = groupChatStorage.senderName+" 在群聊 "+groupChatStorage.groupChatName + " 的聊天内容";
                                this.chatContentVerify = value;
                                this.$nextTick(()=>{
                                    this.viewContentShow = true
                                })
                            }else {
                                this.$message.error(data.message || "密码错误")
                            }
                        })
                    }).catch(() => {
                    });
                }else {
                    this.axios({
                        method:"GET",
                        url:"/api/admin/viewContent/group",
                        params:{
                            password:this.chatContentVerify,
                            id:groupChatStorage.id
                        }
                    }).then(({data})=>{
                        if (data.code===20000){
                            this.messageContent = data.message;
                            this.title = groupChatStorage.senderName+" 在群聊 "+groupChatStorage.groupChatName + " 的聊天内容";
                            this.$nextTick(()=>{
                                this.viewContentShow = true
                            })
                        }else {
                            this.$message.error(data.message || "密码错误")
                        }
                    })
                }
            },
            handleClose() {
                this.$confirm('确认关闭？')
                    .then(_ => {
                        this.viewContentShow = false;
                        this.messageContent = "";
                        this.title = ""
                    })
                    .catch(_ => {});
            },
            sizeChange(size) {
                this.size = size;
                this.listGroupChat()
            },
            currentChange(current) {
                this.current = current;
                this.$store.commit('updateGroupChatPageState', current);
                this.listGroupChat()
            },
        },
    }
</script>

<style scoped>

</style>
