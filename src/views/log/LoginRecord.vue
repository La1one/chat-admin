<template>
    <div>
        <el-card class="main-card">
            <div class="title">{{ this.$route.name }}</div>
            <div class="operation-container">
            </div>
            <el-table style="width: 100%" @selection-change="selectionChange"
                      :row-class-name="tableRowClassName"
                      v-loading="loading" :data="loginRecords">
                <el-table-column prop="title" label="组队标题" align="center"  />
                <el-table-column prop="teamdesc" label="描述" align="center"  />
                <el-table-column prop="crtusername" label="创建人" align="center" >
                </el-table-column>
                <el-table-column prop="gamenames" label="游戏名称" align="center"  />
                <el-table-column prop="maxnumber" label="起团人数" align="center" />
                <el-table-column prop="joinnumber" label="已加入人数" align="center">
                </el-table-column>
                
                <el-table-column label="操作" align="center"  fixed="right">
                    <template slot-scope="scope">
                        <el-popconfirm title="确定删除吗？" style="margin-left: 10px" @confirm="deleteLoginRecord(scope.row.id)">
                            <el-button size="mini" type="text" slot="reference"> <i class="el-icon-delete" /> 下架组队 </el-button>
                        </el-popconfirm>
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
                    :total="total"
                    :page-sizes="[10, 20]"
                    layout="total, sizes, prev, pager, next, jumper" />

            <el-dialog :visible.sync="isDelete" width="30%">
                <div class="dialog-title-container" slot="title"><i class="el-icon-warning" style="color: #ff9900" />提示</div>
                <div style="font-size: 1rem">是否删除选中项？</div>
                <div slot="footer">
                    <el-button @click="isDelete = false">取 消</el-button>
                    <el-button type="primary" @click="deleteLoginRecord(null)"> 确 定 </el-button>
                </div>
            </el-dialog>
        </el-card>
    </div>
</template>

<script>
    export default {
        name: "LoginRecord",
        data(){
            return{
                id:null,
                keywords:null,
                current:1,
                size:10,
                total:0,
                isDelete:false,
                loading:false,
                loginRecords:[],
                loginRecordIds:[],
            }
        },
        mounted() {
          this.loginRecord()
        },
        methods:{
            loginRecord(){
                this.loading = true;
                this.axios({
                    method:"get",
                    url:"/api/users/team/listMyCreate",
                }).then(({data})=>{
                    this.loginRecords = data.data;
                    this.total = data.total;
                    this.loading = false
                })
            },
            searchLoginRecord(){
                this.current = 1;
                this.loginRecord()
            },
            selectionChange(recordIds) {
                this.loginRecordIds = [];
                recordIds.forEach((item) => {
                    this.loginRecordIds.push(item.id)
                })
            },
            deleteLoginRecord(id){
                this.axios.get(`/api/users/team/delete?teamId=${id}`).then(({ data }) => {
                    if (data.code == 20000) {
                        this.$message.success(data.message)
                        this.loginRecord()
                    } else {
                        this.$message.error(data.message)
                    }
                })
            },
            tableRowClassName({row, rowIndex}){

                if (row.isForewarn === 0) {
                    return 'notForewarn';
                } else if (row.isForewarn === 1) {
                    return 'forewarn';
                }
                return '';
            },
            sizeChange(size) {
                this.size = size;
                this.loginRecord()
            },
            currentChange(current) {
                this.current = current;
                this.loginRecord()
            },
        }
    }
</script>

<style scoped>
    /deep/.el-table .notForewarn {
        background: #ffffff;
    }

    /deep/ .el-table .forewarn {
        background: #ffa794;
    }
</style>
