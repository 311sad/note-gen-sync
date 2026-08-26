创建.env文件注册环境变量api和url

使用

```python
ragflow_client = RAGFlow(api_key=api_key,base_url=base_url)

```

初始化ragflowclient

其中的对象有助理chat,知识库datasets

使用client.list_chat([name])获取chat对象,然后chat.datasets获取知识库对象,后续使用对应chat.create_session([name])创建对话并给对话命名,session对象有id属性.

然后用session.ask(query,stream=Ture)问问题后续参数控制是否为流式返回

使用chat.delete_sessions(ids=[session.id])关闭对话

## 创建数据库

    ds = ragflow_client.create_dataset(name=knowledge_base_name, description=description,embedding_model="text-embedding-v3@Tongyi-Qianwen")

获取数据库对象datasets = ragflow_client.list_datasets(id=kb_id,page=1,page_size=10)

文件上传

    dataset.upload_documents(document_list)

必须按照特定文件格式上传,以字典的形式

```python
document_list.append({
                "display_name": file_name,
                "name": file_name,
                "blob": blob
            })
```

  


  


&nbsp;