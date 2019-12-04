LeanCloud 提供了 `Save(AVObject)` 和 `SaveAll(List<AVObject>)` 接口，实现逻辑如下：
1. 遍历查找依赖：根据要保存的 AVObject 对象的 operation 字段中，如果包含 AVObject（或 List<AVObejct>, Dictionary<string, AVObject>），则将所有的 AVObject 对象存放至一个`列表`中。
2. 批次保存：遍历列表，从中查找到「可以」保存的对象（依赖的对象已经全部包含 objectId 或无依赖）。
3. 保存后，列表数据更新，重复步骤 2，即可找到下一批「可以」保存的对象。
4. 直至列表为空（成功）；或中途有错误返回。

保存逻辑重构：
关心问题：循环引用

### 目前支持两种方式：
1. 由 SDK 根据引用关系划分批次（可能是单对象）递归保存
2. 利用 __internalId, __children 字段构建引用关系

### 两种方式优略点：
1. 优点是递归逻辑单一；缺点是请求批次较多
2. 优点是请求批次较少；缺点是需要额外的递归逻辑和字段表示关系

### 步骤：
1. 递归引用关系，根据 `ObjectId == null` 为条件生成 Batch Stack，而调用节点则默认加入 Batch
2. Batch Stack 出栈
3. 从 Batch 中得到 Dirty AVObject 生成 Batch Request 并发送请求
（Dirty 条件是 ObjectId == null 或 Operation.Count > 0）