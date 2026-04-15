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
                                <el-select v-model="causeId" size="small" clearable placeholder="请选择投诉类型" style="margin-left: 1rem">
                                    <el-option
                                            v-for="item in complaintsType"
                                            :key="item.id"
                                            :label="item.name"
                                            :value="item.id">
                                    </el-option>
                                </el-select>
                <el-button type="primary" size="small" icon="el-icon-search" style="margin-left: 1rem"
                           @click="searchComplaints">
                    搜索
                </el-button>
            </div>
        </div>
        <el-table
                v-loading="loading"
                :data="complaintsList"
                style="width: 100%">
            <el-table-column type="expand">
                <template slot-scope="props">
                    <el-form label-position="left" inline class="demo-table-expand">
                        <el-form-item label="投诉人">
                            <span>{{ props.row.complainantName }}</span>
                            <span style="margin-left: 10px;font-weight: bold">ID：</span>
                            <span style="text-decoration: underline">{{props.row.complainant}}</span>
                        </el-form-item>
                        <el-form-item label="被投诉人">
                            <span>{{ props.row.respondentName }}</span>
                            <span style="margin-left: 10px;font-weight: bold">ID：</span>
                            <span style="text-decoration: underline">{{props.row.respondent}}</span>
                        </el-form-item>
                        <el-form-item label="投诉类型">
                            <span><el-tag type="danger">{{ props.row.causeName }}</el-tag></span>
                        </el-form-item>
                        <el-form-item label="反馈内容">
                            <span>{{ props.row.feedbackContent }}</span>
                        </el-form-item>
                        <el-form-item label="投诉描述">
                            <span style="font-weight: 600">{{ props.row.complaintsDesc }}</span>
                        </el-form-item>

                        <el-form-item label="处理人">
                            <span>{{ props.row.processorsName }}</span>
                        </el-form-item>
                        <el-form-item label="举证图片">
                            <el-image
                                    v-for="(item,index) in srcList(props.row.evidencePictures)"
                                    style="width: 50px; height: 50px;margin: 3px"
                                    :src="item"
                                    :key="index"
                                    :preview-src-list="srcList(props.row.evidencePictures)">
                                <div slot="error" class="image-slot">
                                    <i class="el-icon-picture-outline"></i>
                                </div>
                            </el-image>
                        </el-form-item>
                    </el-form>
                </template>
            </el-table-column>
            <el-table-column
                    align='center'
                    label="投诉ID"
                    sortable
                    prop="id">
            </el-table-column>
            <el-table-column
                    align='center'
                    label="投诉状态"
                    prop="status">
                <template slot-scope="scope">
                    <el-tag type="danger" v-if="scope.row.status===0">未处理</el-tag>
                    <el-tag v-else-if="scope.row.status===1">处理中</el-tag>
                    <el-tag type="success" v-else>已完成</el-tag>
                </template>
            </el-table-column>
            <el-table-column
                    align='center'
                    label="处理结果">
                <template slot-scope="scope">
                    <span v-if="scope.row.result===0">失败</span>
                    <span v-else-if="scope.row.result===1">成功</span>
                    <span v-else-if="scope.row.result===2">继续观察</span>
                    <span v-else>未出结果</span>
                </template>
            </el-table-column>
            <el-table-column
                    align='center'
                    sortable
                    label="投诉时间"
                    prop="createTime">
            </el-table-column>
            <el-table-column
                    align='center'
                    fixed="right"
                    label="操作"
                    width="100">
                <template slot-scope="scope">
                    <el-button v-if="scope.row.status===0" type="text" size="small" @click="handle(scope.row.id)"><i class="el-icon-finished"></i> 处理投诉</el-button>
                    <el-button v-else-if="scope.row.status===1" type="text" size="small" @click="complete(scope.row.id)"><i class="el-icon-check"></i> 完成投诉</el-button>
                    <el-button v-else type="text" size="small">--</el-button>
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
                title="反馈结果"
                :visible.sync="completeView"
                width="30%"
                center>
            <div style="margin-bottom: 10px">
                <span style="font-size: 13px;color: red">注意：请认真审核后并给予回复</span>
            </div>
            <el-input
                    type="textarea"
                    show-word-limit
                    maxlength="50"
                    minlength="4"
                    :autosize="{ minRows: 2, maxRows: 2}"
                    placeholder="请简述处理结果"
                    v-model="feedbackContent">
            </el-input>
            <div class="word-item">
               <i>猜你想说：</i>
                <span @click.prevent="guess('证据不足')">证据不足</span>
                <span @click.prevent="guess('未发现异常')">未发现异常</span>
                <span @click.prevent="guess('证据不充分')">证据不充分</span>
            </div>
            <span slot="footer" class="dialog-footer">
    <el-button type="warning" @click="confirmComplete(2)">后续留意</el-button>
     <el-button type="danger" @click="confirmComplete(0)">投诉失败</el-button>
    <el-button type="success" @click="confirmComplete(1)">投诉成功</el-button>

  </span>
        </el-dialog>
    </el-card>
</template>

<script>
    export default {
        name: "UserComplaints",
        created() {
            this.current = this.$store.state.pageState.userComplaints;
            this.getComplaintsList();
            this.getComplaintsType()
        },
        data() {
            return {
                completeId:null,
                complaintsList: [],
                complaintsType:[],
                count: 0,
                current: 1,
                loading:true,
                completeView:false,
                size: 10,
                status: null,
                causeId: null,
                feedbackContent:null,
                options: [{
                    value: '0',
                    label: '待处理'
                }, {
                    value: '1',
                    label: '处理中'
                }, {
                    value: '2',
                    label: '已结束'
                }],
            }
        }, methods: {
            getComplaintsList() {
                this.axios({
                    method: "get",
                    url: "/api/admin/complaints/list",
                    params: {
                        status: this.status,
                        causeId: this.causeId,
                        currentPage:this.current,
                        size:this.size
                    }
                }).then(({data}) => {
                    this.complaintsList = data.data;
                    this.count = data.total;
                    this.loading = false
                })
            },
            getComplaintsType(){
                this.axios({
                    method: "get",
                    url: "/api/users/complaintsCause",
                }).then(({data}) => {
                    this.complaintsType = data.data;
                })
            },
            searchComplaints() {
                this.current = 1;
                this.getComplaintsList()
            },
            handle(id){
                this.axios({
                    method:"put",
                    url:"/api/admin/changeStatus",
                    params:{
                        complaintsId: id,
                        status:1
                    }
                }).then(({data})=>{
                    if (data.code===20000){
                        this.getComplaintsList();
                        this.$message.success("正在处理中")
                    }
                })
            },
            complete(id){
                this.completeView = true;
                this.completeId = id

            },
            confirmComplete(result){
                this.axios({
                    method:"put",
                    url:"/api/admin/changeStatus",
                    params:{
                        complaintsId: this.completeId,
                        status:2,
                        desc: this.feedbackContent,
                        result:result
                    }
                }).then(({data})=>{
                    if (data.code===20000){
                        this.$message.success("已完成");
                        this.getComplaintsList();
                        this.completeView = false
                    }
                })
            },
            guess(content){
                this.feedbackContent = content
            },
            sizeChange(size) {
                this.size = size;
                this.loading = true;
                this.getComplaintsList()
            },
            srcList(str) {
                return str != null ? str.split(",") : null
            },
            currentChange(current) {
                this.current = current;
                this.$store.commit('updateUserComplaintsPageState', current);
                this.loading = true;
                this.getComplaintsList()
            },
        }, mounted() {

        }
    }
</script>

<style scoped>
    /deep/.demo-table-expand {
        font-size: 0;
    }
    /deep/.demo-table-expand label {
        width: 80px;
        font-weight: bold;
        color: #99a9bf;
    }
    /deep/.demo-table-expand .el-form-item {
        margin-right: 0;
        margin-bottom: 0;
        width: 50%;
    }
    .word-item{
        margin-top: 10px;
        font-size: 12px;
        color: #999999
    }
    .word-item span{
        margin: 0 6px 0 0;
        padding: 5px;
        border-radius: 10px;
        background-color: #f1f1f1;
        cursor: pointer;
    }
    .word-item span:hover{
        background-color: #eaeaea;
    }
</style>
