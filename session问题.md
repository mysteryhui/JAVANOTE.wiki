# session与cookie的概念 #

当浏览器和服务器进行交互时，由于http协议是无状态的，服务端无法判断浏览器前后两次请求之间的关联，为了解决这个问题，就出现了cookie和session机制。

###cookie：
cookie是服务器端写入http的响应头中的一些信息，客户端浏览器通过某种方式将这些信息放入内存或者存入本地；下次，当客户端对同一应用发起请求时，客户端会将cookie的信息携带在http头中，传给服务端；这是一种在客户端保持状态的方式。

###session：
由于通过客户端来保持状态会存在安全隐患（如：cookie中的数据被修改），所以又出现了session的机制。即服务端将需要的数据保存在本地，而不是保存在客户端，同时服务端还为客户端生成一个唯一的sessionId，并把sessionId的信息写入到http响应的cookie的jsessionid中；客户端第二次访问时，就会将sessionId写入到http请求头中，这时，服务端会根据sessionId读取保存的数据。

# 浏览器关闭cookie解决方法 #

虽让通过cookie和session能解决http无状态的问题，但是，在浏览器端会出现禁用cookie的现象，即浏览器不会把服务端写入到http响应中的cookie信息保存，这时，浏览器每次对服务端请求时，都不会携带jsessionid信息，所以服务端每次都会重新生成一个sessionId写入到响应流中。验证方式，可以通过将浏览器的cookie进行禁用，然后在浏览器中查看http的请求和响应头中的消息，会发现每次响应的头信息中的jsessionid的值是不一样的，而且请求头中是不包含jsessionid这个字段信息的。

为了解决浏览器禁用cookie的情形，可以通过URL重写和表单隐藏两种方式来强制让每次请求中携带jsessionId的信息。

###URL重写：
把sessionId的信息直接附加在请求的URL后面，即在末尾添加jsessionid，附加后的结果为
> http://...../xxx;jsessionid=ByOK3vjFD75aPnrF7C2HmdnV6QZcEbzWoWiBYEnLerjQ99zWpBng!-145788764

服务单在接受到以上的URL形式时，会自动解析获取sessionId的值

对于服务端，Java可以通过httpServletResponse的encodeURL（'url'）方法来自动实现URL重写，不过该方法需要服务端对每个客户端请求的URL都进行重写才能保证有效。

###表单隐藏：

即服务端在客户端提交的表单中增加一个隐藏的表单域，来将请求中增加sessionId的信息。

将字段隐藏在HTML表单中，但不在客户端显示。比如在第一张页面中输入用户名和密码登陆，服务器生成响应返回第二张页面。当第二张页面提交时可能仍然需要知道来自第一张页面中的用户名。
那么就可以通过隐藏表单域来实现这一连续的过程。当第一张页面提交后，服务器端作出响应返回第二张页面，此页面中用隐藏域记录了来自登陆时的用户名。通俗说就是当服务器回发给客户端的响应中，就同时把用户名再次回发到客户端，用隐藏域隐藏起来，是不可见的。当第二张页面提交时，此隐藏域中的用户名一并随表单提交。这样服务器就仍然可以判断此用户是否与以前的用户相同。于是，再次处理完结果后继续将响应回发给客户端，且此响应中也仍然包含了用户名，在客户端中仍然用隐藏域将这一信息隐藏。
这样就完成了一个连续请求的动作，但是对于用户，这是不可见的。

对于表单的格式就是类似URL重写，即添加如下的隐藏域即可：

    <form action = 'xxx' >
    	<input type='hidden' name='jsessionid' value='需要设置的sessionId的值' />
	</form>

# 集群环境下session同步问题 #

在集群环境下，用户第一次访问应用A1，服务器将需要的数据存入Session中；
当用户第二次请求时，请求消息到到应用A2，这时服务器需要通过Session将用户第一次请求时保存的数据读取出来；
但是因为对于应用A2来说，因为用户第一次请求是向A1发起的，数据也是存在A1的Session上的，这时A2想通过Session取数据时，就会出现取不到数据的情况。


# 集群环境下session同步问题解决方法 #

### session sticky ：
在浏览器进行请求时，通过负载均衡器，能根据每次请求的会话标识来进行请求的转发，将用户的访问都转发到同一台机器上；

**存在问题**：

1. 如果一台服务器宕机了，服务器上的数据就会丢失，这时就需要用户进行再次操作；
2. 会话标识是应用层的信息，那么负载均衡器要将同一个会话的请求都保存到同一个Web服务器上的话，就需要进行应用层的解析，这个开销比第四层交换（LVS负载均衡器属于第四层）要大。
3.  负载均衡器变为一个有状态的节点，要将会话保存到具体的Web服务器的映射。和无状态的节点相比，内存消耗会更大，容灾方面会更麻烦。


### session replication ：

此方案不用再要求负载均衡器保证同一个会话的多次请求必须到同一个Web服务器上了。我们在Web服务器之间增加了会话数据的同步，通过同步就保证了不同Web服务器之间Session数据的一致。一般应用容器都支持Session Replication方式，与Session Sticky方案相比，Session Replication方式对负载均衡器没有那么多的要求。

**存在问题**：

1. 同步Session数据造成了网络带宽的开销。只要Session数据有变化，就需要将数据同步到所有其他机器上，机器越多，同步带来的网络带宽开销就越大。
2. 每台Web服务器都要保存所有Session数据，如果整个集群的Session数据很多（很多人同时访问网站）的话，每台机器用于保存Session数据的内容占用会很严重。

这个方案是靠应用容器来完成Session的复制从而解决Session的问题的，应用本身并不关心这个事情。这个方案不适合集群机器数多的场景。如果只有几台机器，用这个方案是可以的。


### session数据集中存储：
将集群中的所有应用的Session都统一存放起来，可以存入数据库或者缓存中，不同的Session通过SessionId来区分。对于使用redis进行缓存时，可以通过github上的开源项目
> https://github.com/jcoleman/tomcat-redis-session-manager

来完成。该开源项目提供了将Tomcat生成的session都存入一个redis中的方法，由于是在Tomcat中进行集成的，所以应用中只需要按照通常的方式使用session即可。具体配置如下：

需要将网上的代码copy下来，然后打成tomcat-redis-session-manager-1.20.jar(名称可以自己定义)：

![tomcat-redis-manager打包](http://i.imgur.com/eZIJFda.png)


需要的jar包：

	commons-logging-1.1.3.jar
	commons-pool2-2.2.jar
	jedis-2.5.2.jar
	tomcat-juli-8.5.6.jar
	tomcat-redis-session-manager-1.20.jar

Tomcat中需要在context.xml中配置：

    <Valve className="com.orangefunction.tomcat.redissessions.RedisSessionHandlerValve" />  
    <Manager className="com.orangefunction.tomcat.redissessions.RedisSessionManager" 
        host="localhost" 
        port="6379" 
        database="1" 
        maxInactiveInterval="60"/>


