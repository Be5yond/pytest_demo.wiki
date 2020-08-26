# 分层模块化组织自动化测试的实践demo

比如我们需要测试一个系统，海豹系统（seal），对接一个审核平台河马系统（hippo），两个系统分别有自己的前端界面和数据库，系统之间使用MQ进行通信。   
[drawio图]    
我们需要对海豹的服务进行api自动化测试，按照分层设计自动化的代码，结构如下。  

>/lib/   
>> Req.py  ④    
>> db.py   ④    
>> seal.py③   
>> hippo.py③  
 
>/cases/   
>>module_granularity/   
>>>conftest.py②   
>>>test_demo.py①   
 

下面来解释每一层都干了什么以及这么做的好处。
### 1.用例层
> /cases/module_granularity/test_demo.py
> > 使用模块和接口拼装业务场景完成测试   
示例中的代码如下，只看测试方法中的内容
```
def test_audit_pass(self, user, auditor, data, scm):
        with allure.step('1.提交工单'):
            user.create_order()
            user.commit_order(data[0])
            user.cache['order_id'] = user.jsan().json.type()
        with allure.step('2.审核通过'):
            auditor.approve(data[1])
        with allure.step('3.验证工单状态为已通过'):
            user.get_order_detail(data[2])
            user.validate_resp(scm)
```
通过代码看出，这条用例的测试场景是3步，user创建并提交一个工单，auditor对工单审核通过，然后user查询并校验工单状态验证审核结果。   
通过模块化的封装实现代码即是用例，提高了case的**可读性**。   
封装成和业务相关的关键字，也提高了case的编写效率，即**易用性**。   
快速的组合user.commit_order -> auditor.reject - > user.get_order_detail即可完成一条工单被驳回的场景的自动化case。

### 4.会话层    
> /lib/Req.py  
> > 实现http的请求，结果校验函数的实现。    
 
> /lib/db.py（*仓库中没有此文件）   
> > 实现对数据库的连接

  
### 3.接口层    
> /lib/seal.py    
> /lib/hippo.py
> > 创建Seal和Hippo两个类，方法实现和系统相关的交互

### 2.模块层
> /cases/module_granularity/conftest.py
> > 分别对Seal类和Hippo类创建一个实例，user和auditor，对被测系统进行请求。
> > 将一些接口操作组合成工作流，封装fixture，实现通用的业务步骤。

