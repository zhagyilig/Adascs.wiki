# [Configuring-ProxySQL](https://github.com/sysown/proxysql/wiki/Configuring-ProxySQL)
Oliver Voelker edited this page 22 days ago · 4 revisions
# Multi layer configuration system
> 多层配置系统


ProxySQL has a complex yet easy-to-use configuration system suited to serve the following needs:
> ProxySQL具有一个复杂但易于使用的配置系统，可以满足以下需求：

allowing easy dynamic updates to the configuration (this is to allow ProxySQL users to use it in larger infrastructures where zero-downtime provisioning is required). A MySQL-compatible admin interface is available for this very purpose.
> 允许轻松动态更新配置（这是为了让ProxySQL用户可以在需要零宕机时间配置的大型基础架构中使用它）。与MySQL兼容的管理界面可用于此目的。

allowing as many configuration items as possible to be modified dynamically, without requiring a restartof the ProxySQL process
allowing effortless rollback of invalid configuration
This is achieved through a multi-level configuration system where settings are moved from runtime to memory, and persisted to disk as desired.

The 3 levels of configuration consist of the following layers:
> 允许配置动态修改，而不需要重新启动ProxySQL
> 可以回滚无效配置
> 这是通过多级配置系统实现的，其中设置从运行时移到内存，并根据需要持久保存到磁盘。
> 3级配置由以下几层组成：[链接](https://github.com/sysown/proxysql/wiki/Configuring-ProxySQL)