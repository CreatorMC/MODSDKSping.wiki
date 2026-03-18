# DB 模块使用文档（1.3.0+）

## 概述
该模块为 Minecraft 基岩版网易模组提供了 **服务端与客户端之间数据自动同步** 的轻量级数据库封装。基于网易 `ExtraData`（服务端）和 `ConfigData`（客户端）存储组件，结合自定义网络通信，实现了：

- 服务端数据持久化存储
- 客户端本地缓存及实时读写
- 服务端主动推送数据到所有/指定客户端
- 客户端请求修改数据，经服务端版本校验后同步
- 支持**全局数据**（所有玩家共享）和**玩家私有数据**（仅归属玩家可见）

模块提供两个单例类：`ClientDB`（客户端使用）和 `ServerDB`（服务端使用），直接导入即可使用。

---

## 初始化
模块已创建好全局实例，无需手动实例化：

```python
# 客户端
from 你的模组路径.client.ClientDB import clientDB

# 服务端
from 你的模组路径.server.ServerDB import serverDB
```

必须在客户端系统和服务端系统的开头，分别 import clientDB 和 serverDB（MODSDKSpring 自动生成模板中已包含）：

```python
# -*- coding: utf-8 -*-

import mod.client.extraClientApi as clientApi

from TestModScripts.modCommon.modConfig import MOD_NAMESPACE
from TestModScripts.plugins.MODSDKSpring.DB.BaseDB import DB_CHANGE_EVENT
from TestModScripts.plugins.MODSDKSpring.DB.ClientDB import clientDB
from TestModScripts.plugins.MODSDKSpring.Network.NotifyManage import NotifyManage, AllowNotify
from TestModScripts.plugins.MODSDKSpring.core.ListenEvent import ListenEvent

ClientSystem = clientApi.GetClientSystemCls()
compFactory = clientApi.GetEngineCompFactory()

@ListenEvent.InitClient
class TestClient(ClientSystem):

    # noinspection PyMissingConstructor
    def __init__(self, namespace, systemName):
        # 订阅数据
        clientDB.subscribe(MOD_NAMESPACE)

    @ListenEvent.Client(namespace=NotifyManage.NAMESPACE, systemName=NotifyManage.CLIENT_SYSTEM_NAME, eventName=DB_CHANGE_EVENT)
    def dbChangeEvent(self, event):
        # 监听数据变化
        print '客户端改变: ', event
```

```python
# -*- coding: utf-8 -*-

import mod.server.extraServerApi as serverApi

from TestModScripts.modCommon.modConfig import MOD_NAMESPACE
from TestModScripts.plugins.MODSDKSpring.DB.BaseDB import DB_CHANGE_EVENT
from TestModScripts.plugins.MODSDKSpring.DB.ServerDB import serverDB
from TestModScripts.plugins.MODSDKSpring.Network.NotifyManage import NotifyManage, NotifyToClient
from TestModScripts.plugins.MODSDKSpring.core.ListenEvent import ListenEvent

ServerSystem = serverApi.GetServerSystemCls()
compFactory = serverApi.GetEngineCompFactory()

@ListenEvent.InitServer
class TestServer(ServerSystem):

    # noinspection PyMissingConstructor
    def __init__(self, namespace, systemName):
        # 订阅数据
        serverDB.subscribe(MOD_NAMESPACE)

    @ListenEvent.Server(namespace=NotifyManage.NAMESPACE, systemName=NotifyManage.SERVER_SYSTEM_NAME, eventName=DB_CHANGE_EVENT)
    def dbChangeEvent(self, event):
        # 监听数据变化
        print '服务端改变: ', event

```

---

## ClientDB 方法说明
客户端数据库操作均为**异步**：修改请求先进入本地队列，再发送至服务端，待服务端确认成功后才更新本地缓存。查询直接从本地缓存读取。

### insert

- **描述**  
  插入或更新数据。若 `key`（根据 `isPrivate` 自动附加当前玩家 UID）不存在则创建，否则**覆盖整个数据字典**。

- **参数**  
  | 参数名 | 数据类型 | 说明 |
  |--------|----------|------|
  | key | str | 数据标识符，建议使用命名空间前缀（如 `"my_mod_data"`） |
  | value | dict \| None | 要存储的数据字典。若为 `None` 则转为 `{}` |
  | isPrivate | bool | 是否为当前玩家的私有数据。`True` 时自动附加玩家 UID，实现私有数据与全局数据的同名键共存 |

- **示例**  
  ```python
  # 存储全局配置
  clientDB.insert("global_config", {"enable": True, "version": 1})

  # 存储当前玩家私有数据
  clientDB.insert("player_gold", {"gold": 100}, isPrivate=True)
  ```

### delete

- **描述**  
  删除数据。受网易接口限制，实际将数据清空为 `{}`，键名本身依然保留。

- **参数**  
  | 参数名 | 数据类型 | 说明 |
  |--------|----------|------|
  | key | str | 数据标识符 |
  | isPrivate | bool | 是否为当前玩家的私有数据。`True` 时自动附加玩家 UID |

- **示例**  
  ```python
  clientDB.delete("player_gold", isPrivate=True)
  ```

### update

- **描述**  
  更新数据字典中的单个子键。若 `key`（根据 `isPrivate` 自动附加 UID）不存在则自动创建空字典后再设置子键。

- **参数**  
  | 参数名 | 数据类型 | 说明 |
  |--------|----------|------|
  | key | str | 数据标识符 |
  | subkey | str | 要更新的子键 |
  | value | any | 新的子键值 |
  | isPrivate | bool | 是否为当前玩家的私有数据。`True` 时自动附加玩家 UID |

- **示例**  
  ```python
  # 将玩家金币增加 50
  clientDB.update("player_gold", "gold", 150, isPrivate=True)
  ```

### select

- **描述**  
  查询数据。直接从本地缓存读取，若队列中还有未同步的修改，返回的可能是旧值。数据不存在时返回空字典 `{}`。

- **参数**  
  | 参数名 | 数据类型 | 说明 |
  |--------|----------|------|
  | key | str | 数据标识符 |
  | isPrivate | bool | 是否为当前玩家的私有数据。`True` 时自动附加玩家 UID |

- **返回值**  
  `dict` – 当前本地缓存的数据字典。

- **示例**  
  ```python
  gold_data = clientDB.select("player_gold", isPrivate=True)
  current_gold = gold_data.get("gold", 0)
  ```

### subscribe

- **描述**  
  订阅数据前缀。订阅后，玩家进入存档时会自动向服务端请求所有**前缀匹配且属于该玩家私有**的数据，并缓存到本地。推荐在客户端系统 `__init__` 中调用。

- **参数**  
  | 参数名 | 数据类型 | 说明 |
  |--------|----------|------|
  | preKey | str | 订阅的键名前缀（如 `"my_mod_player"`） |

- **示例**  
  ```python
  class MyClientSystem(ClientSystem):
      def __init__(self, namespace, systemName):
          clientDB.subscribe("my_mod_player")
  ```

---

## ServerDB 方法说明
服务端数据库操作均为**同步**，写入持久化存储后立即向相关客户端推送更新。私有数据操作需同时提供 `uid` 和 `playerId`。

### insert
- **描述**  
  插入或更新数据。若 `key+uid` 不存在则创建，否则覆盖整个数据字典。成功后会推送更新到客户端。

- **参数**  
  | 参数名 | 数据类型 | 说明 |
  |--------|----------|------|
  | key | str | 数据标识符 |
  | value | dict \| None | 要存储的数据字典，若为 `None` 则转为 `{}` |
  | uid | str \| int | 私有数据时必须传入，全局数据留空 |
  | playerId | str | 私有数据时必须传入，指定数据归属的玩家实体 ID |

- **示例**  
  ```python
  # 存储全局配置
  serverDB.insert("global_config", {"enable": True, "version": 1})

  # 存储玩家私有数据
  serverDB.insert("player_gold", {"gold": 100}, uid, playerId)
  ```

### delete
- **描述**  
  删除数据。实际将数据清空为 `{}`，键名保留。成功后会推送更新到客户端。

- **参数**  
  | 参数名 | 数据类型 | 说明 |
  |--------|----------|------|
  | key | str | 数据标识符 |
  | uid | str \| int | 私有数据时必须传入，全局数据留空 |
  | playerId | str | 私有数据时必须传入，指定数据归属的玩家实体 ID |

- **示例**  
  ```python
  serverDB.delete("player_gold", uid, playerId)
  ```

### update
- **描述**  
  更新数据字典中的单个子键。若 `key+uid` 不存在则自动创建空字典后再设置子键。成功后会推送更新到客户端。

- **参数**  
  | 参数名 | 数据类型 | 说明 |
  |--------|----------|------|
  | key | str | 数据标识符 |
  | subkey | str | 要更新的子键 |
  | value | any | 新的子键值 |
  | uid | str \| int | 私有数据时必须传入，全局数据留空 |
  | playerId | str | 私有数据时必须传入，指定数据归属的玩家实体 ID |

- **示例**  
  ```python
  serverDB.update("player_gold", "gold", 150, uid, playerId)
  ```

### select
- **描述**  
  查询数据。直接从持久化存储读取，保证实时性。数据不存在时返回空字典 `{}`。

- **参数**  
  | 参数名 | 数据类型 | 说明 |
  |--------|----------|------|
  | key | str | 数据标识符 |
  | uid | str \| int | 私有数据时必须传入，全局数据留空 |

- **返回值**  
  `dict` – 当前存储的数据字典。

- **示例**  
  ```python
  gold_data = serverDB.select("player_gold", uid)
  ```

### subscribe
- **描述**  
  订阅数据前缀。订阅后，当任何客户端加载完成时，会自动将所有**前缀匹配且为全局数据（无 uid）** 批量推送给该客户端。推荐在服务端系统 `__init__` 中调用。

- **参数**  
  | 参数名 | 数据类型 | 说明 |
  |--------|----------|------|
  | preKey | str | 订阅的键名前缀（如 `"my_mod_global"`） |

- **示例**  
  ```python
  class MyServerSystem(ServerSystem):
      def __init__(self, namespace, systemName):
          serverDB.subscribe("my_mod_global")
  ```

---

## 注意事项

1. **uid 与 playerId 的对应**  
   - 客户端私有数据操作：只需提供 `uid`，`playerId` 由模块内部自动获取（当前玩家）。  
   - 服务端私有数据操作：**必须同时提供 `uid` 和 `playerId`**，否则操作无效。  
     *原因：服务端需要知道向哪个玩家推送更新，仅凭 uid 无法确定玩家实体。*

2. **版本控制与并发**  
   服务端为每个数据维护版本号。客户端请求修改时携带本地版本，若服务端版本已更新，则拒绝本次修改并返回最新数据，客户端自动合并后重试。开发者无需手动处理。

3. **异步与同步**  
   - 客户端所有修改操作均为**异步**，立即返回。可通过监听 `DB_CHANGE_EVENT` 获知数据实际更新完成。  
   - 服务端操作是**同步**的，但向客户端的推送是异步网络消息。

4. **数据删除**  
   受网易接口限制，删除操作实际是**清空为 `{}`**，键名依然存在。如需彻底删除，可在业务层约定特殊标记。

5. **订阅前缀唯一性**  
   `subscribe` 的 `preKey` 应具有唯一性，避免订阅到其他模组的数据。建议格式：`"你的模组名_数据类别"`。

6. **本地缓存与实时性**  
   客户端的 `select` 直接从本地缓存读取，可能落后于服务端。如需确保最新数据，应通过服务端查询或等待 `DB_CHANGE_EVENT` 更新。

---

## 事件监听
无论客户端还是服务端，都可以监听本地 `DB_CHANGE_EVENT` 事件，在数据**实际落盘/更新**后做出响应：

```python
from TestModScripts.plugins.MODSDKSpring.Network.NotifyManage import NotifyManage
from TestModScripts.plugins.MODSDKSpring.DB.BaseDB import DB_CHANGE_EVENT

# 客户端示例
@ListenEvent.Client(namespace=NotifyManage.NAMESPACE, systemName=NotifyManage.CLIENT_SYSTEM_NAME, eventName=DB_CHANGE_EVENT)
def onDBChange(self, args):
    key = args["key"]             # 真实的存储键（已拼接 uid）
    newValue = args["newValue"]   # 改变后的数据字典
    oldValue = args["oldValue"]   # 改变前的数据字典
    # 处理数据更新...
```

`DB_CHANGE_EVENT` 需从 `BaseDB` 导入：
```python
from 你的模组路径.common.BaseDB import DB_CHANGE_EVENT
```