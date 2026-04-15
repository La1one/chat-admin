<template>
    <el-card class="main-card">
        <div class="title">{{ this.$route.name }}</div>
        <div class="operation-container">
            <el-button
                    type="success"
                    size="small"
                    icon="el-icon-plus"
                    @click="addFeedbackType"
            >
                新增
            </el-button>
            <div style="margin-left: auto">
                <el-input
                        v-model="keywords"
                        prefix-icon="el-icon-search"
                        size="small"
                        placeholder="请输入类型名称"
                        style="width: 200px;margin-left: 1rem"
                        @keyup.enter.native="feedbackTypes"/>
                <el-button type="primary" size="small" icon="el-icon-search"
                           style="margin-left: 1rem" @click="feedbackTypes">
                    搜索
                </el-button>
            </div>
        </div>
        <el-table
                :data="tableData"
                style="width: 100%">
            <el-table-column align="center" fixed prop="id" label="ID" width="100"></el-table-column>
            <el-table-column align="center" prop="name" label="类型名称"></el-table-column>
            <el-table-column align="center" prop="createTime" label="创建时间"></el-table-column>
            <el-table-column align="center" prop="updateTime" label="更新时间"></el-table-column>
            <el-table-column align="center" prop="username" label="更新人"></el-table-column>
            <el-table-column align="center" prop="preTypeName" label="类型前名称"></el-table-column>
            <el-table-column align="center" fixed="right" label="操作" width="120">
                <template slot-scope="scope">
                    <el-button
                            @click.native.prevent="updateFeedbackType(scope.row)"
                            type="text"
                            size="small">
                        <i class="el-icon-edit"></i> 修改
                    </el-button>
                    <el-button
                            @click.native.prevent="deleteRow(scope.row.id)"
                            type="text"
                            size="small">
                        <span style="color: red" class="el-icon-delete"> 移除</span>
                    </el-button>
                </template>
            </el-table-column>
        </el-table>

        <el-dialog
                :title="type==='add'?'新增反馈类型':'修改反馈类型'"
                :visible.sync="centerDialogVisible"
                width="30%"
                center>
            <el-form ref="form" :model="feedbackForm" label-width="80px">
                <el-form-item label="类型名称">
                    <el-input v-model="feedbackForm.name" size="small"
                              style="width: 250px"
                              placeholder="请输入类型名称"></el-input>
                </el-form-item>
                <el-form-item label="权重">
                    <el-input v-model="feedbackForm.sort" size="small"
                              type="number"
                              min="1"
                              max="10"
                              style="width: 250px"
                              oninput="if(value>10)value=10;if(value<1)value=1"
                              placeholder="请输入1~10,数值越大权重越大"></el-input>
                </el-form-item>
            </el-form>
            <span slot="footer" class="dialog-footer">
    <el-button @click="centerDialogVisible = false">取 消</el-button>
    <el-button type="primary" @click="confirmAddOrUpdate">确 定</el-button>
  </span>
        </el-dialog>
    </el-card>
</template>

<script>
    export default {
        name: "FeedbackType",
        data() {
            return {
                feedbackForm:{
                    id:null,
                    name:null,
                    sort:1,
                },
                type: null,
                centerDialogVisible: false,
                keywords: null,
                tableData: []
            }
        },
        mounted() {
            this.feedbackTypes()
        },
        methods: {
            feedbackTypes() {
                this.axios({
                    method: "get",
                    url: "api/admin/feedback/type",
                    params: {
                        keywords: this.keywords
                    }
                }).then(({data}) => {
                    this.tableData = data.data
                })
            },
            updateFeedbackType(row){
                this.reset();
                this.feedbackForm.id = row.id;
                this.feedbackForm.name = row.name;
                this.feedbackForm.sort = row.sort;
                this.centerDialogVisible = true
            },
            addFeedbackType() {
                this.reset();
                this.type = "add";
                this.centerDialogVisible = true
            },
            confirmAddOrUpdate(){
                if (this.feedbackForm.id && this.type!=='add'){
                    this.axios({
                        method:"put",
                        url:"/api/admin/feedbackType",
                        data:this.feedbackForm
                    }).then(({data})=>{
                        if (data.flag){
                            this.$message.success(data.message);
                            this.feedbackTypes();
                            this.centerDialogVisible = false;

                        }else{
                            this.$message.error(data.message)
                        }

                    })
                }else{
                    this.axios({
                        method:"post",
                        url:"/api/admin/feedbackType/add",
                        data:this.feedbackForm
                    }).then(({data})=>{
                        if (data.flag){
                            this.$message.success(data.message);
                            this.feedbackTypes();
                            this.centerDialogVisible = false
                        }else{
                            this.$message.error(data.message)
                        }
                    })
                }
            },
            reset(){
                this.feedbackForm={
                    id:null,
                    name:null,
                    sort:1,
                };
                this.type = null;
            },
            deleteRow(id) {
                this.$confirm('此操作将永久删除该反馈类型, 是否继续?', '提示', {
                    confirmButtonText: '确定',
                    cancelButtonText: '取消',
                    type: 'warning'
                }).then(() => {
                    this.axios({
                        method:"delete",
                        url:`/api/admin/feedback/type/${id}`
                    }).then(({data})=>{
                        if (data.flag){
                            this.$message.success(data.message);
                            this.feedbackTypes();
                        }else{
                            this.$message.error(data.message)
                        }
                    })
                }).catch(() => {
                    this.$message({
                        type: 'info',
                        message: '已取消删除'
                    });
                });

            }
        }
    }
</script>

<style scoped>

</style>
