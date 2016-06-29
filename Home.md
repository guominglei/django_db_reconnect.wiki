 背景：

    1、MySQL对一个连接的最大时效是1个月。
    2、django处于性能考虑，更改了数据库连接的机制。由每次访问建立一个数据库连接改为进程内创建一次连接。
    3、django connections 对象只记录了数据库连接对象（settings 里边对应的mysql 设置名称）是否存在，但是没有机制确保底层的socket是否可用。

对策：

    1、在调用方法中加入try ... except

        实例：

    def testConn_2():
        from django.db import connections
        try:
            p = Product.objects.all()
            print p
        except Exception,e:
            print e
            error_code  = e[0]
            if error_code == 2006:
                db = Product._base_manager.db
                connections[db].connect()

    2、为类定制queryset
    步骤1、定义管理类

    from django.db.models import Manager
    from django.db.models.query import QuerySet
    from django.db import connections


    class ProductQuerySet(QuerySet):


        def iterator(self):

            try:
                for item in super(ProductQuerySet, self).iterator():
                    yield item
            except Exception, e:
                error_code = e[0]
                if error_code == 2006:
                    connections[self.db].connect()
                    for item in super(ProductQuerySet, self).iterator():
                        yield item


    class ProductManager(Manager):

        def get_queryset(self):
            return ProductQuerySet(self.model, using=self._db, hints=self._hints)

        步骤2、在某个类中引用

    objects = ProductManager()

    3、修改django源码

        修改源码 django/db/backends/utils.py 中类CursorWrapper 相关代码。

    def execute(self, sql, params=None):
        self.db.validate_no_broken_transaction()
        self.db.set_dirty()
        with self.db.wrap_database_errors:
            if params is None:
                try:
                    result = self.cursor.execute(sql)
                except Exception,e:
                    if e.args[0] == 2006:
                        self.db.connect()
                        self.cursor = self.db.create_cursor()
                        result = self.cursor.execute(sql)
            else:
                try:
                    result = self.cursor.execute(sql, params)
                except Exception,e:
                    if e.args[0] == 2006:
                        self.db.connect()
                        self.cursor = self.db.create_cursor()
                        result = self.cursor.execute(sql,params)

            return result

    def executemany(self, sql, param_list):
        self.db.validate_no_broken_transaction()
        self.db.set_dirty()
        with self.db.wrap_database_errors:
            try:
                result=self.cursor.executemany(sql, param_list)
	        except Exception,e:
                if e.args[0] == 2006:
                    self.db.connect()
                    self.cursor = self.db.create_cursor()
                    result = self.cursor.executemany(sql, param_list)

            return result

