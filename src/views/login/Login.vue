<template>
    <div class="login-container">
        <div class="login-card">
            <div class="login-title">管理员登录</div>
            <el-form status-icon :model="loginForm" :rules="rules" ref="ruleForm" class="login-form">
                <el-form-item prop="username">
                    <el-input
                            v-model="loginForm.username"
                            prefix-icon="el-icon-user-solid"
                            placeholder="用户名"
                            @keyup.enter.native="login"/>
                </el-form-item>
                <el-form-item prop="password">
                    <el-input
                            v-model="loginForm.password"
                            prefix-icon="iconfont el-icon-mymima"
                            show-password
                            placeholder="密码"
                            @keyup.enter.native="login"/>
                </el-form-item>
            </el-form>
            <el-button type="primary" @click="login">登录</el-button>
        </div>
        <div>
            <el-dialog
                    :title="''"
                    :show-close="false"
                    :visible.sync="validationVisible"
                    :before-close="validationHandleClose"
                    width="330px">
                <LoginValidation :xl="this.xl" :yl="this.yl" :sliderName="this.sliderName" :username="this.loginForm.username"
                                 v-if="validationVisible"
                                 @closeValidation="closeValidation"
                                 @successValidation="successValidation"/>
            </el-dialog>
        </div>
    </div>
</template>

<script>
    import {generaMenu} from '@/assets/js/menu'
    import LoginValidation from "../../components/SliderValidation/LoginValidation"
    export default {
        components:{
            LoginValidation
        },
        data: function () {
            return {
                validationVisible:false,
                xl:null,
                yl:null,
                sliderName:null,
                loginForm: {
                    username: '',
                    password: ''
                },
                rules: {
                    username: [{required: true, message: '用户名不能为空', trigger: 'blur'}],
                    password: [{required: true, message: '密码不能为空', trigger: 'blur'}]
                }
            }
        },
        methods: {
            login() {
                this.$refs.ruleForm.validate((valid) => {
                    if (valid) {
                        this.axios({
                            method: "get",
                            url: "/api/sliderlocation",
                            params:{
                                type:"accountLogin"
                            }
                        }).then(({data}) => {
                            this.xl = data.data.xl;
                            this.yl = data.data.yl;
                            this.sliderName = data.data.sliderName;
                            this.validationVisible = true;
                        })
                    }
                })
            },
            validationHandleClose() {
                this.loading = false;
                this.validationVisible = false
            },
            closeValidation(){
                this.validationHandleClose()
            },
            successValidation() {
                this.validationVisible = false;
                const that = this;
                let param = new URLSearchParams();
                param.append('account', that.loginForm.username);
                param.append('password', that.loginForm.password);
                that.axios.post('/api/user/login', param).then(({data}) => {
                    console.log(data,'====打印data');
                    
                    if (data && data.flag) {
                        that.$store.commit('login', data.data);
                        generaMenu();
                        that.$message.success('登录成功');
                        that.$router.push({path: '/'})
                    }else {
                        this.$message.error(data.message)
                    }
                })
            },
        }
    }
</script>

<style scoped>
    .login-container {
        width: 100vw;
        position: absolute;
        top: 0;
        bottom: 0;
        right: 0;
        left: 0;
        background: url("https://img.kookapp.cn/assets/item/resources/login-back.png?x-oss-process=style") center center / cover no-repeat;
    }

    .login-card {
        position: absolute;
        top: 0;
        bottom: 0;
        right: 0;
        background: #f9f9f9;
        padding: 170px 60px 180px;
        width: 350px;
    }

    .login-title {
        color: #303133;
        font-weight: bold;
        font-size: 1rem;
    }

    .login-form {
        margin-top: 1.2rem;
    }

    .login-card button {
        margin-top: 1rem;
        width: 100%;
    }
</style>
