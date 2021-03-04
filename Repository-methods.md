# Repository Methods
1. `T Find(ObjectId id);`
Finds document by ObjectId.

2. `T Find(Expression<Func<T, bool>> condition);`
Finds document by LINQ express.

3. `Tuple<IEnumerable<T>, long> Get(int currentPage, int pageSize, Expression<Func<T, bool>> condition = null);`
Gets documents by condition specified or gets all documents if condition is not passed. Paged records.

4. `Tuple<IEnumerable<T>, long> Get(int currentPage, int pageSize, FilterDefinition<T> filter = null, SortDefinition<T> sort = null);`
Gets documents by filter definition & sort definition. Paged records.

5. `IEnumerable<T> Get(Expression<Func<T, bool>> condition = null);`
Gets documents by condition specified or gets all documents if condition is not passed.

6. `IEnumerable<T> GetIn<TField>(Expression<Func<T, TField>> field, IEnumerable<TField> values);`
Gets document with IN filter.

7. `T Insert(T instance);`
Inserts a single document.

8. `BulkWriteResult<T> BulkInsert(IEnumerable<T> instances);`
Bulk inserts documents.

9. `bool Update(T instance);`
Updates single document.

10. `bool Delete(ObjectId id, bool logical = true);`
Deletes single record by Id, hard or soft based on logical value.

11. `long Count(Expression<Func<T, bool>> condition = null);`
Counts document by LINQ expression.

12. `bool Exists(Expression<Func<T, bool>> condition);`
Checks for existence by LINQ expression.

13. `bool IsCollectionCapped();`
Checks if collection is capped.

14. `void DropCollection();`
Drops collection.