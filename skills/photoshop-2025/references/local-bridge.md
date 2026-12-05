# Photoshop 本机直连状态排查

状态工具可能在已有打开文档、但 UXP 暂时返回空的活动文档时报告 Cannot read properties of null (reading 'id')。默认图层查询也可能找不到文档。此时通过 Photoshop 本机直连的 photoshop_batch_play 发送以下只读描述符来发现文档。

读取文档数量的描述符：

~~~json
{"_obj":"get","_target":[{"_property":"numberOfDocuments"},{"_ref":"application","_enum":"ordinal","_value":"targetEnum"}]}
~~~

查询各文档 ID 的描述符。将 _index 从 1 到返回的文档数量逐个替换：

~~~json
{"_obj":"get","_target":[{"_property":"documentID"},{"_ref":"document","_index":1}]}
~~~

取返回的 documentID 作为 photoshop_layers 的显式 documentId。图层结果也包含文档名称、尺寸等信息。根据用户给出的名称或路径确认目标。如果仅有一个文档且用户指向当前文档，可以用这个 ID。有多个文档且目标不明确时，先确认目标。索引随文档变化，每次重新读取。编辑前仍需让 Photoshop 明确以目标文档为活动文档，或验证每条编辑描述符都能显式定位该文档。
