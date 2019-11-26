LeanCloud 提供了 `Save(AVObject)` 和 `SaveAll(List<AVObject>)` 接口，实现逻辑如下：

1. 遍历查找依赖：根据要保存的 AVObject 对象的 operation 字段中，如果包含 AVObject（或 List<AVObejct>, Dictionary<string, AVObject>），则将所有的 AVObject 对象存放至一个`列表`中。
2. 批次保存：遍历列表，从中查找到「可以」保存的对象（依赖的对象已经全部包含 objectId 或无依赖）。
3. 保存后，列表数据更新，重复步骤 2，即可找到下一批「可以」保存的对象。
4. 直至列表为空（成功）；或中途有错误返回。