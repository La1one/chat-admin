<template>
    <el-card class="main-card">
        <div class="title">{{ this.$route.name }}</div>
        <div class="operation-container">
            <div style="margin-left: auto">
                <el-input placeholder="输入ID" v-model="id" clearable size="small"
                          style="width: 200px;margin-right: 1rem"></el-input>
                <el-input placeholder="输入标题" v-model="keywords" clearable size="small"
                          style="width: 200px"></el-input>
                <el-button type="primary" size="small" icon="el-icon-search" style="margin-left: 1rem" @click="searchNotify">
                    搜索
                </el-button>
            </div>
        </div>
        <el-table
                :header-cell-style="{'text-align':'center'}"
                :cell-style="{'text-align':'center'}"
                :data="tableData"
                style="width: 100%">
            <el-table-column
                    label="ID">
                <template slot-scope="scope">
                    {{ scope.row.id }}
                </template>
            </el-table-column>
            <el-table-column
                    label="通知时间"
                    width="200">
                <template slot-scope="scope">
                    <i class="el-icon-time"></i>
                    <span style="margin-left: 10px">{{ scope.row.createTime }}</span>
                </template>
            </el-table-column>
            <el-table-column
                    label="标题"
                    >
                <template slot-scope="scope">
                            <el-tag size="medium">{{ scope.row.notifyTitle }}</el-tag>
                </template>
            </el-table-column>
            <el-table-column
                    label="通知内容"
                    width="300">
                <template slot-scope="scope">
                    <span >{{ scope.row.notifyContent }}</span>
                </template>
            </el-table-column>
            <el-table-column
                    label="发布人ID"
                    >
                <template slot-scope="scope">
                    <el-tag type="danger" class="id-class">
                        <span>{{ scope.row.publisher }}</span></el-tag>

                </template>
            </el-table-column>
            <el-table-column
                    label="接收人ID"
                    >
                <template slot-scope="scope">
                    <el-tag type="success" class="id-class">
                        <span>{{ scope.row.receiver }}</span></el-tag>

                </template>
            </el-table-column>
            <el-table-column
                    label="是否已读"
                    >
                <template slot-scope="scope">
                    <el-tag v-if="scope.row.isRead===0">未阅读</el-tag>
                    <el-tag v-else type="warning">已阅读</el-tag>
                </template>
            </el-table-column>
            <el-table-column label="操作">
                <template slot-scope="scope">
                    <el-button
                            size="mini"
                            type="danger"
                            @click="deleteNotify(scope.row.id)">删除</el-button>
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
                :page-sizes="[6, 12,18]"
                layout="total, sizes, prev, pager, next, jumper"/>

    </el-card>
</template>

<script>
    export default {
        name: "Notify",
        data() {
            return {
                id:null,
                keywords:null,
                current:1,
                size:6,
                total:0,
                tabPosition: 'left',
                tableData: []
            };
        },
        mounted() {
          this.notifyList()
        },
        methods:{
            notifyList(){
              this.axios({
                  method:"get",
                  url:"/api/admin/notifyList",
                  params:{
                      currentPage: this.current,
                      size: this.size,
                      id:this.id,
                      keywords:this.keywords
                  }
              }).then(({data})=>{
                  this.tableData = data.data;
                  this.total = data.total
              })
            },
            searchNotify(){
                this.current = 1;
                this.currentChange(this.current)
            },
            deleteNotify(id){

                this.$confirm('此操作将永久删除该条记录，您确定要删除？', '提示', {
                    confirmButtonText: '确定',
                    cancelButtonText: '取消',
                    type: 'warning'
                }).then(() => {
                    this.axios({
                        method:"delete",
                        url:"/api/admin/notify",
                        params:{
                            id:id
                        }
                    }).then(({data})=>{
                        if (data.code===20000){
                            this.$message.success("删除成功");
                            this.notifyList()
                        }else {
                            this.$message.error("删除失败")
                        }
                    })
                }).catch(() => {
                    this.$message({
                        type: 'info',
                        message: '已取消删除'
                    });
                });

            },
            sizeChange(size) {
                this.size = size;
                this.notifyList()
            },
            currentChange(current) {
                this.current = current;
                this.$store.commit('updateNotifyState', current);
                this.notifyList()
            },
        }
    }
</script>

<style scoped>
.id-class{
    cursor: pointer;
}
</style>
