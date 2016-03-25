  一. 项目中使用hibernate
 1、获取hibernate，官网地址http://hibernate.org/orm/downloads/

 2、Hibernate工作流程
 获取它的configuration，通过configuration得到SessionFactory，通过SessionFactory得到session之后就可以操作数据库了。

3、数据库中建立表（这里使用mysql数据库）
_CREATE TABLE user (_
   _id INT(10) NOT NULL,_
   _name VARCHAR(50) NOT NULL,_
   _age INT(3) NOT NULL,_
   _PRIMARY KEY ('id')_
_);_

4、在工程中建立相关的pojo类
`public class User {`
	`private Integer id;`
	`private String name;`
	`private int age;`
	
	`public User(Integer id, String name, int age) {`
		`this.id = id;`
		`this.name = name;`
		`this.age = age;`
	`}`
	
	`public User() {`
		`super();`
	`}`
	
	`public Integer getId() {`
		`return id;`
	`}`
	`public void setId(Integer id) {`
		`this.id = id;`
	`}`
	`public String getName() {`
		`return name;`
	`}`
	`public void setName(String name) {`
		`this.name = name;`
	`}`
	`public int getAge() {`
		`return age;`
	`}`
	`public void setAge(int age) {`
		`this.age = age;`
	`}`
	`@Override`
	`public String toString() {`
		`return "User [id=" + id + ", name=" + name + ", age=" + age + "]";`
	`}`
`}`

5、在项目的src目录下建立hibernate.cfg.xml（可以到包下拷贝，修改下相关的信息）
<?xml version='1.0' encoding='utf-8'?>
<!DOCTYPE hibernate-configuration PUBLIC
        "-//Hibernate/Hibernate Configuration DTD 3.0//EN"
        "http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">
<hibernate-configuration>
        
  <session-factory>
    <!-- Database connection settings -->
    <property name="connection.driver_class">com.mysql.jdbc.Driver</property>
    <property name="connection.url">jdbc:mysql://localhost:3306/my_info</property>
    <property name="connection.username">root</property>
    <property name="connection.password">Oubaichun!123</property>

    <!-- JDBC connection pool (use the built-in) -->
    <property name="connection.pool_size">1</property>

    <!-- SQL dialect -->
    <property name="dialect">org.hibernate.dialect.HSQLDialect</property>

    <!-- Enable Hibernate's automatic session context management -->
    <property name="current_session_context_class">thread</property>

    <!-- Disable the second-level cache  -->
    <property name="cache.provider_class">org.hibernate.cache.internal.NoCacheProvider</property>

    <!-- Echo all executed SQL to stdout -->
    <property name="show_sql">true</property>

    <mapping resource="com/ssh/pojo/User.hbm.xml"/>
  </session-factory>
</hibernate-configuration>

6、在pojo类同级目录下建立xxx.hbm.Xml（可以到包下拷贝，修改相关信息）
<?xml version="1.0"?>
<!DOCTYPE hibernate-mapping PUBLIC 
	"-//Hibernate/Hibernate Mapping DTD 3.0//EN"
	"http://www.hibernate.org/dtd/hibernate-mapping-3.0.dtd">

<hibernate-mapping package="com.ssh.pojo">
	<class name="User" table="user">
		<id name="id" column="user_id">
			<generator class="assigned"/>
		</id>
		<property name="name" column="user_name" not-null="true"/>
		<property name="age" column="user_age" not-null="true"/>		
	</class>
</hibernate-mapping>

7、好已经搭建完成可以开始测试了
public static void main(String[] args){
	User u = new User();
	u.setId(3);
	u.setName("wanwu");
	u.setAge(20);
		
	Configuration cfg = new Configuration();
	@SuppressWarnings("deprecation")
	SessionFactory sf = cfg.configure().buildSessionFactory();
	Session session = sf.openSession();
	session.beginTransaction();
	session.save(u);
	session.getTransaction().commit();
	session.close();
	sf.close();
}

总结：
可能出现的相关异常解决方法
1、Exception in thread "main" org.hibernate.MappingException: invalid configuration
   org.xml.sax.SAXParseException; lineNumber: 5; columnNumber: 25; 文档无效: 找不到语法。
   这是应为hibernate.cfg.xml配置文件错了，这里是由于拷贝文件的时候他把相关声明放到了<hibernate-configuration>里面，而本次需要放到外面。如下
        <hibernate-configuration xmlns="http://www.hibernate.org/xsd/hibernate-configuration"
        xsi:schemaLocation="http://www.hibernate.org/xsd/hibernate-configuration hibernate-configuration-4.0.xsd"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
把上面的改为
<?xml version='1.0' encoding='utf-8'?>
<!DOCTYPE hibernate-configuration PUBLIC
        "-//Hibernate/Hibernate Configuration DTD 3.0//EN"
        "http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">
<hibernate-configuration>

2、WARN: Duplicate entry '3' for key 'PRIMARY'
    这里可以看出是主键重复了，已经在数据库中指定了递增，而我在程序中也设置了主键。

3、ids for this class must be manually assigned before calling save(): com.ssh.pojo.User
    主键生成策略的问题。一下附上相关策略的说明。

附：
“assigned”
主键由外部程序负责生成，在   save()   之前指定一个。
   
“hilo”
通过hi/lo   算法实现的主键生成机制，需要额外的数据库表或字段提供高位值来源。
   
“seqhilo”
与hilo   类似，通过hi/lo   算法实现的主键生成机制，需要数据库中的   Sequence，适用于支持   Sequence   的数据库，如Oracle。
   
“increment”
主键按数值顺序递增。此方式的实现机制为在当前应用实例中维持一个变量，以保存着当前的最大值，之后每次需要生成主键的时候将此值加1作为主键。这种方式可能产生的问题是：不能在集群下使用。
   
“identity”
采用数据库提供的主键生成机制。如DB2、SQL   Server、MySQL   中的主键生成机制。
   
“sequence”
采用数据库提供的   sequence   机制生成主键。如   Oralce   中的Sequence。
   
“native”
由   Hibernate   根据使用的数据库自行判断采用   identity、hilo、sequence   其中一种作为主键生成方式。
   
“uuid.hex”
由   Hibernate   基于128   位   UUID   算法   生成16   进制数值（编码后以长度32   的字符串表示）作为主键。
   
“uuid.string”
与uuid.hex   类似，只是生成的主键未进行编码（长度16），不能应用在   PostgreSQL   数据库中。
     
“foreign”
使用另外一个相关联的对象的标识符作为主键。

