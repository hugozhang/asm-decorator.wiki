### 本地方法调用链
> `---time=2019-11-25 10:19:24.518;thread_name=DubboServerHandler-192.168.17.74:30001-thread-67;id=eb;is_daemon=true;priority=5;TCCL=sun.misc.Launcher$AppClassLoader@4dfd245f
    `---[504.938ms] com.juma.tgm.waybill.service.impl.WaybillServiceImpl.searchForManageSys
        +---[403.494ms] com.juma.tgm.waybill.service.impl.WaybillServiceImpl.search
        |   +---[0.004ms] com.juma.tgm.waybill.service.impl.WaybillCommonServiceImpl.structPageCondition
        |   +---[min=0.002ms,max=0.006ms,total=0.045ms,count=15] com.juma.tgm.waybill.service.impl.WaybillServiceImpl.allowChangeCar
        |   +---[min=8.141ms,max=18.341ms,total=175.98ms,count=15] com.juma.tgm.waybill.service.impl.WaybillParamServiceImpl.findByWaybillId
        |   +---[min=0.001ms,max=0.006ms,total=0.027ms,count=15] com.juma.tgm.waybill.service.impl.WaybillCommonServiceImpl.getWaybillById
        |   `---[min=6.194ms,max=13.793ms,total=127.962ms,count=15] com.juma.tgm.waybill.service.impl.WaybillAmountServiceImpl.loadByWaybillId
        |       `---[min=0.001ms,max=0.005ms,total=0.021ms,count=15] com.juma.tgm.waybill.service.impl.WaybillAmountServiceImpl.getMapper
        +---[13.79ms] com.juma.tgm.waybill.service.impl.WaybillAmountServiceImpl.findByFilter
        +---[11.828ms] com.juma.tgm.tools.service.impl.VmsCommonServiceImpl.listByVendorId
        `---[min=0.001ms,max=15.978ms,total=32.299ms,count=15] com.juma.tgm.tools.service.impl.BusinessAreaCommonServiceImpl.loadAreaName
            `---[min=10.139ms,max=14.188ms,total=24.327ms,count=2] com.juma.tgm.tools.service.impl.AuthCommonServiceImpl.loadBusinessArea

### 缓存功能应用
@Cache(group = "aa",key = "u.a",expire = 1,timeUnit = TimeUnit.HOURS)
    public User get(User u)  {
        User user = new User();
        user.getA();
        return user;
    }
***
