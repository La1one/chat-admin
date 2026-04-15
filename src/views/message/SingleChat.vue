<template>
    <el-card class="main-card">
        <div class="title">{{ this.$route.name }}</div>
        <div class="operation-container">
            <div style="margin-left: auto">
                <el-input placeholder="请输入发送人" v-model="sender"
                          clearable size="small" style="width: 200px;
                          margin-right: 1rem"></el-input>
                <el-input placeholder="请输入接收人" v-model="receiver" clearable size="small"
                          style="width: 200px"></el-input>
                <el-button type="primary" size="small" icon="el-icon-search" style="margin-left: 1rem"
                           @click="searchChat">
                    搜索
                </el-button>
            </div>
        </div>
        <el-table
                :data="chatData"
                v-loading="loading"
                style="width: 100%">
            <el-table-column fixed prop="senderName" label="发送人" align="center"></el-table-column>
            <el-table-column prop="receiverName" label="接收人" align="center"></el-table-column>
            <el-table-column
                    align="center"
                    prop="content"
                    label="内容"
            >
                <template slot-scope="scope">
                    <div v-html="scope.row.content"></div>
                </template>
            </el-table-column>
            <el-table-column
                    align="center"
                    prop="isSendSuccessfully"
                    label="是否发送成功"
            >
                <template slot-scope="scope">
                    <div v-if="scope.row.isSendSuccessfully==1"><el-tag type="success">成功</el-tag></div>
                    <div v-else><el-tag type="danger">失败</el-tag></div>
                </template>
            </el-table-column>
            <el-table-column align="center" prop="createTime" label="发送时间"  sortable></el-table-column>
            <el-table-column
                    align="center"
                    fixed="right"
                    label="操作"
                    width="100px"
            >
                <template slot-scope="scope">
                    <el-button @click="contentDetails(scope.row)" type="text" size="small"><i class="el-icon-view"/> 查看内容</el-button>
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
        name: "SingleChat",
        created() {
            this.current = this.$store.state.pageState.singleChat;
            this.listSingleChat()
        },
        data() {
            return {
                title:"",
                chatContentVerify:null,
                viewContentShow:false,
                loading: true,
                messageType: null,
                chatData: [],
                messageContent:"",
                typePerson: "fromUserId",
                sender: null,
                receiver: null,
                current: 1,
                size: 10,
                count: 0
            }
        },
        methods: {
            listSingleChat() {
                this.loading = true;
                this.axios({
                    method:"get",
                    url:"api/admin/chatStorage",
                    params:{
                        sender:this.sender,
                        receiver:this.receiver,
                        currentPage:this.current,
                        size:this.size
                    }
                }).then(({data})=>{
                    this.chatData = data.data;
                    this.count = data.total;
                    this.loading = false
                })
            },
            searchChat() {
                this.current = 1;
                this.listSingleChat()
            },
            contentDetails(chat) {
                if (this.chatContentVerify===null){
                    this.$prompt('请输入登入密码', '密码校验', {
                        confirmButtonText: '确定',
                        cancelButtonText: '取消',
                    }).then(({ value }) => {
                        this.axios({
                            method:"GET",
                            url:"/api/admin/viewContent/single",
                            params:{
                                password:value,
                                id:chat.id
                            }
                        }).then(({data})=>{
                            if (data.code===20000){
                                this.messageContent = data.message;
                                this.title = chat.senderName +" 与 " + chat.receiverName + " 的聊天记录";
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
                        url:"/api/admin/viewContent/single",
                        params:{
                            password:this.chatContentVerify,
                            id:chat.id
                        }
                    }).then(({data})=>{
                        if (data.code===20000){
                            this.messageContent = data.message;
                            this.title = chat.senderName +" 与 " + chat.receiverName + " 的聊天记录";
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
                this.listSingleChat()
            },
            currentChange(current) {
                this.current = current;
                this.$store.commit('updateSingleChatPageState', current)
                this.listSingleChat()
            },
        },
    }
</script>

<style scoped>
/deep/.chatContent img{
    width: 70px !important;
    height: 70px;
}
</style>
