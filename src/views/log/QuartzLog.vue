<template>
  <el-card class="main-card">
    <el-row :gutter="10" class="mb8">
      <el-col :span="1.5">
        <el-button type="primary" icon="el-icon-add" size="small" @click="deleteJobLogs">新增投票信息 </el-button>
      </el-col>
    </el-row>
    <el-table
      :default-sort="{ prop: 'createTime', order: 'descending' }"
      style="width: 100%"
      :data="jobLogs"
      v-loading="loading"
      @selection-change="selectionChange">
      <!-- <el-table-column type="selection" width="55" align="center" /> -->
      <el-table-column label="编号" width="80" align="center" prop="id"> </el-table-column>
      <el-table-column label="投票标题" align="center" prop="title" :show-overflow-tooltip="true" />
      <el-table-column label="投票备注信息" align="center" prop="tpdesc" :show-overflow-tooltip="true" />
      <el-table-column label="创建人" align="center" prop="crtusername" :show-overflow-tooltip="true">
        <template slot-scope="scope">
          <el-tag>
            {{ scope.row.crtusername }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column label="投票内容" align="center" prop="youxixinxi" :show-overflow-tooltip="true" />

      <!-- <el-table-column label="操作" align="center" class-name="small-padding fixed-width">
        <template slot-scope="scope">
          <el-button size="mini" type="text" icon="el-icon-delete" @click="deletetp(scope.row)">删除投票</el-button>
        </template>
      </el-table-column> -->
    </el-table>
    <el-dialog
      title="创建投票信息"
      :visible.sync="toupiaoVisible"
      width="50%"
      :close-on-click-modal="false"
      :close-on-press-escape="false"
      :show-close="false"
    >
      <el-form :model="toupiao" label-width="100px">
        <el-form-item label="投票名称">
          <el-input v-model="toupiao.title" style="width: 100%"></el-input>
        </el-form-item>

        <el-form-item label="游戏名称">
          <el-tree
            :data="data"
            style="border: 1px solid #eee"
            show-checkbox
            @check="getCheckedNodestoupiao"
            node-key="id"
          >
          </el-tree>
        </el-form-item>
        <el-form-item label="投票描述">
          <el-input
            type="textarea"
            :autosize="{ minRows: 4, maxRows: 6 }"
            v-model="toupiao.tpdesc"
            style="width: 100%"
          ></el-input>
        </el-form-item>
      </el-form>
      <span slot="footer" class="dialog-footer">
        <el-button @click="toupiaoVisible = false">取 消</el-button>
        <el-button type="success" @click="submittoupiao()">创建</el-button>
      </span>
    </el-dialog>
  </el-card>
</template>

<script>

export default {
  
  created() {
    if (this.$route.params.quartzId == 'all') {
      this.jobId = 0
    } else if (this.$route.params.quartzId !== null) {
      this.jobId = this.$route.params.quartzId
    }
    this.listJobLogs()
    this.listJobGroups()
    this.getallhobby()
  },
  data() {
    return {
      loading: true,
      toupiaoVisible: false,
      toupiao: {
        title: '',
        tpdesc: '',
      },
      current: 1,
      polar: {},
      size: 10,
      count: 0,
      open: false,
      jobId: 0,
      jobLog: {},
      searchParams: {},
      jobGroups: [],
      jobLogIds: [],
      jobLogs: [],
      dateRange: [],
      data: []
    }
  },
  methods: {
    getallhobby() {
      this.axios.get(`/api/serverHobby/list`).then((res) => {
        console.log(res, "爱好");
        let datas = res.data.data || [];
        this.data = datas.map((item) => {
          return {
            label: item.name,
            id: item.id,
          };
        });
      });
    },
    getCheckedNodestoupiao(e1, e2) {
      this.toupiao.items = e2.checkedNodes.map((item) => {
        return item.label;
      });
    },
    submittoupiao() {
      console.log(this.toupiao, "=====");
      this.toupiao.crtuserid = "18";
      this.axios.post(`/api/users/tp/create`, this.toupiao).then((res) => {
        console.log(res, "=====");
        if (res.status == 200) {
          this.toupiaoVisible = false;
          this.listJobLogs()
        }
      });
    },
    selectionChange(jobLogs) {
      this.jobLogIds = []
      jobLogs.forEach((item) => {
        this.jobLogIds.push(item.id)
      })
    },
    listJobGroups() {
      this.axios.get('/api/admin/jobLogs/jobGroups').then(({ data }) => {
        this.jobGroups = data.data
      })
    },
    listJobLogs() {
      if (this.jobId === 0) {
        this.searchParams.jobId = null
      } else {
        this.searchParams.jobId = this.jobId
      }
      this.searchParams.current = this.current
      this.searchParams.size = this.size
      this.searchParams.startTime = this.dateRange[0]
      this.searchParams.endTime = this.dateRange[1]
      this.axios.get('/api/users/tp/list').then(({ data }) => {
        console.log(data, '==========data')
        this.jobLogs = data.data.map((item) => {
            return {
              ...item.game,
              gameItem: item.gameItem,
              youxixinxi: item.gameItem
                .map((itemes) => {
                  return itemes.nameitem;
                })
                .join(";"),
            };
          });
        this.loading = false
      })
    },
    sizeChange(size) {
      this.size = size
      this.listJobLogs()
    },
    currentChange(current) {
      this.current = current
      this.listJobLogs()
    },
    deleteJobLogs() {
      this.toupiaoVisible = true
    },
    clean() {
      this.axios.delete('/api/admin/jobLogs/clean').then(({ data }) => {
        if (data.flag) {
          this.$notify.success({
            title: '成功',
            message: '清空成功'
          })
          this.listJobLogs()
        } else {
          this.$notify.error({
            title: '失败',
            message: '清空失败'
          })
        }
      })
    },
  }
}
</script>

<style scoped></style>
