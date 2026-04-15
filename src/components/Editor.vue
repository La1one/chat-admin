<template>
    <div>
        <vue-editor
                ref="editor"
                id="editor"
                @text-change="onTextChange"
                @input="inputContent"
                maxlength="30"
                :editor-toolbar="customToolbar"
                v-model="content">
        </vue-editor>
    </div>
</template>

<script>
    import Vue from 'vue'
    import SlideVerify from 'vue-monoplasty-slide-verify';
    Vue.use(SlideVerify);
    import { VueEditor } from "vue2-editor"
    export default {
        name: "ChatEditor",
        components:{
            VueEditor
        },
        props:{
            parentContent:{
                type:String,
                default:null
            }
        },
        data(){
            return{
                content:this.parentContent,
                editorUrl:null,
                customToolbar: [
                    ["bold", "italic", "underline"],
                    [{ list: "ordered" }, { list: "bullet" }]
                ]
            }
        },methods:{
            onTextChange(value){

            },
            inputContent(event){
                    this.$emit('listenContent',event)
            },
            reset(){
                this.content = "请输入公告内容"
            },
            setContent(content){
                this.content = content
            },
        },mounted() {

        },
    }
</script>

<style scoped>
    /deep/.ql-editor{
        min-height: 230px;
        padding: 0 15px 15px 15px;
        border-bottom: none;
    }
    /deep/.quillWrapper .ql-snow.ql-toolbar{
        padding-bottom:0
    }
    /deep/.ql-snow .ql-tooltip{
        margin-left: 130px;
    }

    /deep/.el-button{

        padding:12px 25px
    }
    /deep/.el-button:focus, .el-button:hover{
        color: #3ba2f4;
        background-color: #adaeb1;
    }
</style>
