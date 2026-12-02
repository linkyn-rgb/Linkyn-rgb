# 开发日志

按施工顺序记录每个模块的收尾状态。设计文档负责「要做成什么样」，这里只记「已经做到哪」。最新在上。

## 2026-12-02 · 数据层：12 张表的模型并入

- 新增 7 个模型：`Category`（自关联树）、`Sources`、`Tags`、`Shelf`（`user_book` / `Readinglogs`）、`BorrowRecord`、`Chapter`、`Review`
- `Book` / `User` 补齐全套关系：多对多 `categories` / `sources` / `tags`，一对多 `shelves` / `readinglogs` / `borrow_records` / `chapters` / `reviews`
- 三张中间表：`book_categories`、`book_sources`、`book_tags`
- `models/__init__.py` 全量导出，`Base.metadata` 可建全部 12 张表
- 本笔只并模型；Schemas 与各模块路由随后并入，仓库当前仍只能跑认证 + 图书

## 2026-11-26 · 认证模块收尾

- 注册账号唯一性做了两道：预查给友好提示，并发下由唯一索引兜底（`IntegrityError` → 400）
- 登出补降级：写黑名单失败记 warning、fail-open 放行，与鉴权处口径一致
- 登出保持幂等：`oauth2_scheme` 只验签、不查黑名单
- 验收：重名 400 / 登出后旧 token 401 / 重复登出 200 / Redis 停机时登出 200

## 2026-11-19 · 图书（部分并入）

- `books` 表 + 五个接口：列表、搜索、详情、新增、榜单占位
- 校验：入参开 `extra="forbid"`，书名作者 `min_length=1`；分页响应用 `{items, total}`
- 不含依赖其他表的部分：分类 / 来源筛选（第 3 步）、`status`（第 6 步）、`rating`（第 8 步），随对应模块补回
- 实测：列表 / 详情 / 404 / 搜索 / 新增

## 2026-11-19 · 用户认证（初次并入）

- `users` 表：`account` 唯一且作为登录账号，`password` 只存 bcrypt 哈希
- 注册 / 登录 / 登出三接口；`security.py` 负责签发校验，`dep.py` 负责验签 → 查黑名单 → 查库
- 连接串改从环境变量 / `.env` 读取，仓库附 `.env.example`
