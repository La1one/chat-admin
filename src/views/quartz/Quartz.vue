<template>
  <el-card class="main-card">
    <el-row :gutter="10" class="mb8">
      <el-col :span="1.5">
        <el-button type="primary" icon="el-icon-plus" size="small" @click="handleAdd">新增游戏偏好</el-button>
      </el-col>
    </el-row>
    <div style="margin-top: 5px">
      <el-table border style="width: 100%" :data="jobs" @selection-change="selectionChange" v-loading="loading">
        <el-table-column label="偏好名称" width="160" align="center" prop="name" :show-overflow-tooltip="true" />
        <el-table-column label="偏好描述" align="center" prop="serverdesc" />
        <el-table-column label="创建时间" align="center" width="160">
          <template slot-scope="scope">
            {{ scope.row.createTime | dateTime }}
          </template>
        </el-table-column>
        <el-table-column align="center" label="偏好封面">
          <template slot-scope="scope">
            <div class="demo-image__preview">
              <el-image
                style="width: 30px; height: 30px"
                :src="srcList(scope.row.pic) != null ? srcList(scope.row.pic)[0] : null"
                :preview-src-list="srcList(scope.row.pic)">
                <div slot="error" class="image-slot">
                  <i class="el-icon-picture-outline"></i>
                </div>
              </el-image>
            </div>
          </template>
        </el-table-column>
        <el-table-column label="操作" align="center" class-name="small-padding fixed-width">
          <template slot-scope="scope">
            <el-popconfirm title="确定删除吗？" style="margin-left: 10px" @confirm="deleteJobs(scope.row.id)">
              <el-button size="mini" type="text" slot="reference">删除</el-button>
            </el-popconfirm>
          </template>
        </el-table-column>
      </el-table>
    </div>
    <el-dialog :visible.sync="isDelete" width="30%">
      <div class="dialog-title-container" slot="title"><i class="el-icon-warning" style="color: #ff9900" />提示</div>
      <div style="font-size: 1rem">是否删除选中项？</div>
      <div slot="footer">
        <el-button @click="isDelete = false">取 消</el-button>
        <el-button type="primary" @click="deleteJobs(null)"> 确 定 </el-button>
      </div>
    </el-dialog>
    <el-dialog :title="title" :visible.sync="dialogFormVisible" width="800px" append-to-body>
      <el-form ref="dataForm" :model="job"  label-width="120px">
        <el-row>
          <el-col :span="12">
            <el-form-item label="偏好名称" prop="jobName">
              <el-input v-model="job.name" placeholder="请输入偏好名称" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="偏好描述" prop="jobName">
              <el-input v-model="job.serverdesc" placeholder="请输入偏好描述" />
            </el-form-item>
          </el-col>
          <el-col :span="24">
            <el-form-item label="图标" prop="">
              <el-upload
                class="avatar-uploader"
                action="/api/upload/oss"
                :show-file-list="false"
                :headers="headers"
                :on-success="updateAvatar">
                <img v-if="pic" :src="job.pic" class="avatar" />
                <i v-else class="el-icon-plus avatar-uploader-icon" />
              </el-upload>
            </el-form-item>
          </el-col>
        </el-row>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogFormVisible = false">取 消</el-button>
        <el-button type="primary" @click="handleEditOrUpdate">确 定</el-button>
      </div>
    </el-dialog>
  </el-card>
</template>
<script>
import Crontab from '@/components/Crontab'
import router from '@/router'
export default {
  components: { Crontab },
  created() {
    this.listJobGroups()
    this.listJobs()
  },
  data() {
    return {
      job: {},
      copyJob: {},
      title: '',
      loading: true,
      headers: { Authorization: 'Bearer ' + sessionStorage.getItem('token') },
      isDelete: false,
      current: 1,
      size: 10,
      count: 0,
      dialogFormVisible: false,
      openCron: false,
      expression: '',
      openView: false,
      editOrUpdate: true,
      searchParams: {},
      jobGroups: [],
      jobs: [],
      jobIds: [],
      rules: {
        jobName: [{ required: true, message: '偏好名称不能为空', trigger: 'blur' }],
        invokeTarget: [{ required: true, message: '偏好描述不能为空', trigger: 'blur' }]
      }
    }
  },
  methods: {
    updateAvatar(response) {
      if (response.flag) {
        this.$message.success('上传成功')
        this.job.pic = response.message
      } else {
        this.$message.error('上传失败')
      }
    },
    sizeChange(size) {
      this.size = size
      this.listJobs()
    },
    currentChange(current) {
      this.current = current
      this.listJobs()
    },
    listJobGroups() {
      this.axios.get('/api/admin/jobs/jobGroups').then(({ data }) => {
        this.jobGroups = data.data
      })
    },
    srcList(str) {
      return str != null ? str.split(',') : null
    },
    listJobs() {
      this.searchParams.current = this.current
      this.searchParams.size = this.size
      this.axios.get('/api/serverHobby/list').then(({ data }) => {
        this.jobs = data.data
        this.loading = false
      })
    },
    reset() {
      this.searchParams = {}
      this.listJobs()
    },
    selectionChange(jobs) {
      this.jobIds = []
      jobs.forEach((item) => {
        this.jobIds.push(item.id)
      })
    },
    changeStatus(job) {
      this.axios
        .put('/api/admin/jobs/status', {
          id: job.id,
          status: job.status
        })
        .then(({ data }) => {
          if (data.flag) {
            this.$notify.success({
              title: '成功',
              message: '修改成功'
            })
            this.listJobs()
          } else {
            this.$notify.error({
              title: '失败',
              message: '修改失败'
            })
          }
        })
    },
    deleteJobs(id) {
      let param = {}
      if (id == null) {
        param = { data: this.jobIds }
      } else {
        param =  [id] 
      }
      this.axios.post('/api/serverHobby/del', param).then(({ data }) => {
        if (data.flag) {
          this.$notify.success({
            title: '成功',
            message: '删除成功'
          })
          this.listJobs()
        } else {
          this.$notify.error({
            title: '失败',
            message: '删除失败'
          })
        }
        this.isDelete = false
      })
    },
    handleShowCron() {
      this.expression = this.job.cronExpression
      this.openCron = true
    },
    handleAdd() {
      this.editOrUpdate = false
      this.job = {}
      this.title = '新增任务'
      this.dialogFormVisible = true
    },
    handleChange(jobId) {
      this.editOrUpdate = true
      this.title = '编辑任务'
      this.axios.get('/api/admin/jobs/' + jobId).then(({ data }) => {
        this.job = data.data
      })
      this.dialogFormVisible = true
    },
    crontabFill(value) {
      this.job.cronExpression = value
    },
    handleEditOrUpdate() {
      // if (this.editOrUpdate === true) {
      //   this.axios.put('/api/admin/jobs', this.job).then(({ data }) => {
      //     if (data.flag) {
      //       this.$notify.success({
      //         title: '修改成功',
      //         message: data.message
      //       })
      //       this.listJobs()
      //     } else {
      //       this.$notify.error({
      //         title: '修改失败',
      //         message: data.message
      //       })
      //     }
      //     this.dialogFormVisible = false
      //   })
      // } else if (this.editOrUpdate === false) {
        this.axios.post('/api/serverHobby/save', this.job).then(({ data }) => {
          if (data.flag) {
            this.$notify.success({
              title: '添加成功',
              message: data.message
            })
            this.listJobs()
          } else {
            this.$notify.error({
              title: '添加失败',
              message: data.message
            })
          }
          this.dialogFormVisible = false
        })
      // }
    },
    handleCommand(command, row) {
      switch (command) {
        case 'handleRun':
          this.handleRun(row)
          break
        case 'handleView':
          this.handleView(row)
          break
        case 'handleJobLog':
          this.handleJobLog(row.id)
          break
        default:
          break
      }
    },
    handleRun(job) {
      let params = {
        id: job.id,
        jobGroup: job.jobGroup
      }
      this.axios.put('/api/admin/jobs/run', params).then(({ data }) => {
        if (data.flag) {
          this.$notify.success({
            title: '执行成功',
            message: data.message
          })
        } else {
          this.$notify.error({
            title: '执行失败',
            message: data.message
          })
        }
      })
    },
    handleView(job) {
      this.openView = true
      this.job = job
    },
    handleJobLog(jobId) {
      router.push({ path: '/quartz/log/' + jobId })
    },
    openLog() {
      router.push({ path: '/quartz/log/all' })
    },
    afterClosed() {
      this.job = ''
    }
  }
}
</script>
<style>
.el-textarea__inner {
  resize: none !important;
}
</style>
