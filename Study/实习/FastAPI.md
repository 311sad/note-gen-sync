## 引入依赖

安装 `fastapi` 核心库以及用于运行服务器的 ASGI 服务器 `uvicorn`

```
from fastapi import FastAPI

# 1. 创建 FastAPI 实例
app = FastAPI()


# 2. 定义一个根路径的 GET 路由
@app.get("/")
def read_root():
  return {"message": "Hello World"}
```

创建实例后使用修饰器定义路由和处理函数

运行uvicorn main:app --reload命令后，访问/docs网址查看Swagger格式的开发文档

## 数据验证

使用Pydantic，实现数据验证，数据转换，错误拦截

```
from pydantic import BaseModel


class Item(BaseModel):
  name: str
  price: float
  is_offer: bool = None
```

错误响应的状态码为422 Unprocessable Entity，并包含一个JSON格式的响应体，其中包含内容：

> - **错误位置 (**`loc`**)**：具体是哪个字段出了问题（例如 `["body", "price"]`）。
> - **错误原因 (**`msg`**)**：为什么验证失败（例如 `Input should be a valid number, unable to parse string as a number`）。
> - **错误类型 (**`type`**)**：错误的分类（例如 `float_parsing`）。

###    如何自定义校验异常提示与错误码？

在 FastAPI 中，当数据校验失败时，框架会默认抛出 `RequestValidationError` 异常。我们可以使用 **异常处理器 (Exception Handler)** 来捕获它，从而完全自定义返回的 JSON 结构或错误码 🛠️。

我们可以通过遍历 `exc.errors()` 获取到具体的错误字段（`loc`）和错误类型（`type`），然后用我们写好的中文词典把英文提示替换掉，来实现将英文错误信息转换为中文错误信息，具体实现使用时再去学。

```
from fastapi import FastAPI, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse

app = FastAPI()


@app.exception_handler(RequestValidationError)
async def validation_exception_handler(
    request: Request, exc: RequestValidationError
):
  return JSONResponse(
      status_code=400,  # 自定义错误码
      content={
          "code": 400,
          "message": "请求参数校验失败",
          "errors": exc.errors(),  # 这里包含具体的错误详情
      },
  )
```

##   模块划分

使用APIRouter，为使用该实例的所有修饰器的URL添加前缀prefix

```
# users.py
from fastapi import APIRouter

router = APIRouter(prefix="/users", tags=["用户模块"])


@router.get("/")
def get_users():
  return [{"username": "Alice"}, {"username": "Bob"}]
```

在主路由中，使用app.include_router(users_router)挂载子模块

通过这种方式来划分大项目中的各个文件

### 模块复用（依赖注入）

通过Depends（）函数实现依赖注入，从而实现模块调用其他模块中的函数（依赖项）

```
@app.get("/items/")
def read_items(db=Depends(get_db)):
  # 这里的 db 参数会自动接收 get_db() 的返回值
  return {"db_status": "connected"}
```

&nbsp;