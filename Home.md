索引

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [概要](#概要)
- [注册Factory](#注册factory)
  - [Framework](#framework)
  - [Net6](#net6)
- [类库依赖](#类库依赖)
  - [Framework](#framework-1)
  - [Net6](#net6-1)
- [创建DbContext](#创建dbcontext)
  - [单库](#单库)
  - [多库](#多库)
- [重写方法](#重写方法)
  - [获取连接串](#获取连接串)
  - [实体设置](#实体设置)
  - [自定义表名](#自定义表名)
  - [Aop操作](#aop操作)
- [具体示例](#具体示例)
  - [DbContext](#dbcontext)
  - [初始化实体](#初始化实体)
  - [单库](#单库-1)
  - [多库](#多库-1)
  - [连接串](#连接串)

<!-- /code_chunk_output -->

# 概要
该类库封装了SqlSugar的一些基础功能（根据连接串创建client（scope）实例、更改表名规则等），方便开发者使用。
# 注册Factory
## Framework
``` xml
<system.data>
		<DbProviderFactories>
			<remove invariant="MySql.Data.MySqlClient" />
			<add name="MySQL Data Provider" invariant="MySql.Data.MySqlClient" description=".Net Framework Data Provider for MySQL" type="MySqlConnector.MySqlConnectorFactory, MySqlConnector, Version=2.0.0.0, Culture=neutral, PublicKeyToken=d33d3e53aa5f8c92"/>
		</DbProviderFactories>
	</system.data>
```
## Net6
``` csharp
 DbProviderFactories.RegisterFactory("System.Data.SqlClient", SqlClientFactory.Instance);
 DbProviderFactories.RegisterFactory("MySql.Data.MySqlClient", MySqlConnectorFactory.Instance);
```
# 类库依赖
- [Microsoft.Data.SqlClient (>=5.1.1)](https://www.nuget.org/packages/Microsoft.Data.SqlClient/5.1.1)
- [MySqlConnector (>=2.2.5)](https://www.nuget.org/packages/MySqlConnector/2.2.5)
## Framework
- [SqlSugar (>=5.1.4.93)](https://www.nuget.org/packages/SqlSugar/5.1.4.93)
- [MySql.Data (>=8.1.0)](https://www.nuget.org/packages/MySql.Data/8.1.0)
## Net6
- [SqlSugarCore (>=5.1.4.93)](https://www.nuget.org/packages/SqlSugarCore/5.1.4.93)
# 创建DbContext
## 单库
``` csharp
    internal class TestDBClientContext : SqlSugarClientDbContext
    {
        public TestDBClientContext() : base("connectionName") { }

        public SimpleClient<TestModel> TestModel { get { return new SimpleClient<TestModel>(Db) } }

        protected override void Aop(SqlSugarClient db)
        {
             db.Aop.OnLogExecuting = (sql, pars) => Console.WriteLine(sql, pars);
        }
    }
```
## 多库
``` csharp
     internal class TestDBClientContext : SqlSugarClientDbContext
    {
        public TestDBClientContext() : base("test_sqlserver","test_mysql") { }

        public SimpleClient<TestModel> TestModelSqlServer { get { return new SimpleClient<TestModel>(Db.GetConnection("test_sqlserver")); } }
        public SimpleClient<TestModel> TestModelMySQL { get { return new SimpleClient<TestModel>(Db.GetConnection("test_mysql")); } }

        protected override void Aop(SqlSugarClient db)
        {
            if (db.IsAnyConnection("test_sqlserver"))
                db.GetConnection("test_sqlserver").Aop.OnLogExecuting = (sql, pars) => Console.WriteLine(sql, pars);
            if (db.IsAnyConnection("test_mysql"))
                db.GetConnection("test_mysql").Aop.OnLogExecuting = (sql, pars) => Console.WriteLine(sql, pars);
        }
    }
```
# 重写方法
## 获取连接串
- 可以重写获取连接串方法来实现连接串自定义配置
- 默认实现：从connectionStrings获取
``` csharp
    protected override ConnectionStringSettings GetConnection(string connectionName)
    {
        return ConfigurationManager.ConnectionStrings[connectionName];
    }
```
## 实体设置
- 重写实体设置方法来实现实体定制化
- 默认实现：无
``` csharp
    protected override void SetEntity(PropertyInfo property, EntityColumnInfo entityColumn)
    {
        var attributes = property.GetCustomAttributes(true);

        if (attributes.Any(it => it is KeyAttribute))
        {
            entityColumn.IsPrimarykey = true; 
        }
    }
```
## 自定义表名
- 重写自定义表名来实现表名定制化
- 默认实现：在MySQL下将"."替换为"_"，如果是dbo开头则去掉dbo
``` csharp
    protected override void SetTableName(Type type, EntityInfo entity, DbType dbType)
    {
        if (dbType == DbType.MySql)
        {
            string tableName = entity.DbTableName;
            var replacedName = $"{tableName.Replace("[", "").Replace("]", "").Replace('.', '_')}";
            entity.DbTableName = replacedName;
        }
    }
```
## Aop操作
- 重写Aop实现Aop的相关操作（示例：输出sql）
- 默认实现：无
``` csharp
   protected override void Aop(SqlSugarClient db)
   {
        db.Aop.OnLogExecuting = (sql, pars) => Console.WriteLine(sql, pars);
   }
```
# 具体示例
## DbContext
``` csharp
   internal class TestDBClientContext : SqlSugarClientDbContext
   {
        public TestDBClientContext(params string[] connectionNames) : base(connectionNames) { }

        public SimpleClient<PersionDetail> PersionDetailSqlServer { get { return new SimpleClient<PersionDetail>(Db.GetConnection("test_sqlserver")); } }
        public SimpleClient<PersionDetail> PersionDetailMySQL { get { return new SimpleClient<PersionDetail>(Db.GetConnection("test_mysql")); } }

        protected override void Aop(SqlSugarClient db)
        {
            if (db.IsAnyConnection("test_sqlserver"))
                db.GetConnection("test_sqlserver").Aop.OnLogExecuting = (sql, pars) => Console.WriteLine(sql, pars);
            if (db.IsAnyConnection("test_mysql"))
                db.GetConnection("test_mysql").Aop.OnLogExecuting = (sql, pars) => Console.WriteLine(sql, pars);
        }
    }
```
## 初始化实体
``` csharp
   private PersionDetail InitObject()
   {
        return new PersionDetail()
        {
            Code = Guid.NewGuid().ToString(),
            CnName = nameof(PersionDetail),
            Creator = nameof(PersionDetail),
            EnName = nameof(PersionDetail),
            Data = nameof(PersionDetail),
            CreateTime = DateTime.Now,
            SortNo = 1
        };
    }
```
## 单库
``` csharp
    [Test]
    public void SqlServerTest()
    {
        var obj = InitObject();
        var db = new TestDBClientContext("test_sqlserver");
        db.PersionDetailSqlServer.InsertOrUpdate(obj);

        var objLoad = db.PersionDetailSqlServer.GetFirst(x => x.Code == obj.Code);
        Assert.Multiple(() =>
        {
            Assert.That(objLoad.Code, Is.EqualTo(obj.Code));
            Assert.That(Math.Abs((obj.CreateTime - objLoad.CreateTime).TotalSeconds), Is.LessThan(1));
        });

        db.PersionDetailSqlServer.DeleteById(obj.Code);

        var loaded = db.PersionDetailSqlServer.GetFirst(x => x.Code == obj.Code);
        Assert.That(loaded, Is.Null);
    }
```
## 多库
``` csharp
    [Test]
    public void MultiDatabaseTest()
    {
        var obj = InitObject();
        var db = new TestDBClientContext("test_sqlserver", "test_mysql");
        {
            Console.WriteLine("sqlserver");
            db.PersionDetailSqlServer.InsertOrUpdate(obj);

            var objLoad = db.PersionDetailSqlServer.GetFirst(x => x.Code == obj.Code);
            Assert.Multiple(() =>
            {
                Assert.That(objLoad.Code, Is.EqualTo(obj.Code));
                Assert.That(Math.Abs((obj.CreateTime - objLoad.CreateTime).TotalSeconds), Is.LessThan(1));
            });

            db.PersionDetailSqlServer.DeleteById(obj.Code);

            var loaded = db.PersionDetailSqlServer.GetFirst(x => x.Code == obj.Code);
            Assert.That(loaded, Is.Null);
        }

        {
            Console.WriteLine("mysql");
            db.PersionDetailMySQL.InsertOrUpdate(obj);

            var objLoad = db.PersionDetailMySQL.GetFirst(x => x.Code == obj.Code);
            Assert.Multiple(() =>
            {
                Assert.That(objLoad.Code, Is.EqualTo(obj.Code));
                Assert.That(Math.Abs((obj.CreateTime - objLoad.CreateTime).TotalSeconds), Is.LessThan(1));
            });

            db.PersionDetailMySQL.DeleteById(obj.Code);

            var loaded = db.PersionDetailMySQL.GetFirst(x => x.Code == obj.Code);
            Assert.That(loaded, Is.Null);
        }
    }
```
## 连接串
``` xml
<connectionStrings>
    <add name="test_sqlserver" connectionString="Data Source=.;Initial Catalog=testDB;UID=test;PWD=123456;enlist=false;TrustServerCertificate=true;" providerName="System.Data.SqlClient"/>
    <add name="test_mysql" connectionString="server=localhost;port=3306;database=testDB;uid=root;password=;" providerName="MySql.Data.MySqlClient"/>
</connectionStrings>
```