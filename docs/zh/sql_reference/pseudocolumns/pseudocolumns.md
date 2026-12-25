# 伪列

伪列的行为类似表中的列，但并不存储在表中。可以查询伪列，但不能插入、更新或删除伪列的值。伪列也类似无参数函数，但无参数函数通常对结果集中的每一行返回相同值，伪列通常对每一行返回不同值。例如，`SYSDATE` 在一条语句中通常返回同一个当前时间，而 `ROWNUM` 对每一行返回不同序号。

本章包含下列部分：

- [层次查询伪列](hierarchical_query_pseudocolumns.md)
- [序列伪列](sequence_pseudocolumns.md)
- [ROWID 伪列](rowid_pseudocolumn.md)
- [ROWNUM 伪列](rownum_pseudocolumn.md)
- [ROWSCN 伪列](rowscn_pseudocolumn.md)
