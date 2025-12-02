# Schema内の外部キー制約を全て削除する方法
1. 対象スキーマの外部キー制約を一覧取得

`SELECT
    tc.table_schema,
    tc.table_name,
    tc.constraint_name
FROM
    information_schema.table_constraints AS tc
WHERE
    tc.constraint_type = 'FOREIGN KEY'
    AND tc.table_schema = 'your_schema_name';`

2. 外部キー削除用SQLを自動生成
すべての外部キーを削除するSQL文は以下のようになります。

`SELECT 
    'ALTER TABLE "' || tc.table_schema || '"."' || tc.table_name || 
    '" DROP CONSTRAINT "' || tc.constraint_name || '";'
FROM 
    information_schema.table_constraints AS tc
WHERE 
    tc.constraint_type = 'FOREIGN KEY'
    AND tc.table_schema = 'your_schema_name';`

3. 生成されたSQLを実行
上記クエリを実行すると、削除用のALTER TABLE ... DROP CONSTRAINT ...;文が一覧で出てきます。
そのSQL文をコピーし、PGAdminのクエリエディタで実行してください。