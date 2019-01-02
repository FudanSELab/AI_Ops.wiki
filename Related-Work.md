### FD4C: Automatic Fault Diagnosis Framework for Web Applications in Cloud Computing
    （FD4C：云计算中Web应用程序的自动故障诊断框架）  
        基于云环境自动故障诊断框架，也用到特征选择等， 主要关注两种类型的故障：  
            1. 内部故障（例如，CPU占用，内存泄漏，磁盘故障和网络故障）  
            2. 由工作负载激增引起的性能异常  
        discuess 部分中也谈到了注入故障，与故障相关的指标，自动诊断，半监督机器学习等   
        文章提出一种使用在线增量聚类方法识别访问模式，将特定访问模式中的工作负载和应用程序性能进行建模，找到它们的相关性。在工作负载急剧变化时，通过它们的相关系数变化来检测故障。主要关注是在工作负载急剧变化时，应用程序的系统性能指标是否有对应的变化，如果是相关系数发生明显变化，则可能出现了故障。  
        1. 虽然作者对于故障检测方法分类是自己总结的，没有明显出处，但是否可以考虑借鉴它所分类的方法，来说明我们的方法更好，因为他总结了传统的和云环境中的方法。  
        2. 作者对于故障只关注两类： 内部故障（CPU占用、内存泄漏、磁盘故障和网络故障）和工作负载激增时导致的性能异常。为什么要这么划分作者没有解释。在我们的故障划分中，我们更全面，但是我们没有考虑磁盘、网络故障，可能在最后总结不足的时候，可以考虑是否提下。  


### Failure Diagnosis for Distributed Systems Using Targeted Fault Injection
        （基于目标故障注入的分布式系统故障诊断）  
            本文基于openstack 的云平台，也是自动注入故障类型，建立分布式系统故障数据库，  
            当生产环境出现了故障，就在数据库里面匹配故障。基于新故障注入技术 ，研究出一种目标故障注入工具（TFI)  
        限制和讨论部分文中如此描述：如果生产环境中的故障类型不是我们在故障注入中适应到的类型的一部分，我们的方法可能无法准确的给出故障根源（if the fault type in production is not one of the types we used in the fault injection, our method will not be able to provide accurate root cause of the problem.）    
            本文介绍了一种将故障注入和数据分析相结合的分布式系统故障诊断自动化方法。作者使用故障注入来填充目标分布式系统的故障数据库。当从生产环境报告故障时，查询数据库来匹配最相似的故障。基于相似故障产生相似故障的假设，作者使用来自匹配故障的信息作为提示来定位所报告故障的实际根本原因。   
            与我们的研究相似点：
            1. 作者用到了分布式链路监控工具
            2. 作业的故障定位主要使用Trace
            3. 作者有对故障进行分类
            4. 预测生产系统的故障  

### Microscope： Pinpoint Performance Issues with Causal Graphs in Micro-service Environments
        （显微镜：在因果图中查明微服务环境的性能问题）  
            本文实验分为三个阶段：  
            1. 数据收集  
            2. 因果图构建  
            3. 原因推断  
            其中为了模拟pod 性能的问题，考虑了三种方式：  
            1. CPU 耗尽， 使用了一个用于POSIX系统的故意简单的工作负载生成器，用于耗尽注入容器中的CPU资源;  
            2. NetworkJam：我们使用Linux中的流量控制工具"tc"来延迟网络数据包;   
            3. Container Pause：为了模拟服务实例的挂断状态，我们使用Docker的“PAUSE”命令暂停容器。  
        为了评估Mircoscope的有效性，上述每个故障将在每个服务实例中注入5次以上，持续1分钟。故障喷射总数为240  

### CauseInfer: Automatic and distributed performance diagnosis with hierarchical causality graph in large distributed systems
        （CauseInfer：在大型分布式系统中使用分层因果图进行自动和分布式性能诊断）  
            主要讲的是运行时环境变化，导致的性能问题  
        以上两篇，相关工作部分可以参考：  
            1. 基于日志的方法  
            2. 基于跟踪trace的方法  
            3. 基于签名的方法  
            4. 基于依赖图的方法  

### Generating Realistic Logically Unreasonable Faulty Data for Fault Injection
    （为故障注入生成真实的逻辑上不合理的故障数据）  
        这篇文章谈到了故障注入策略，引入了三种不同的约束否定策略用于故障注入，即否定原子约束，否定CNF子句，否定整体约束，并通过实验研究来研究它们的有效性。此外，本文还提出了一种最小约束变量松弛技术，以确保新生成的故障数据尽可能接近原始正常输入，因此可能更加真实。  
    
### Self-adaptive cloud monitoring with online anomaly detection
    (具有在线异常检测的自适应云监控)  
        本文基于云系统，提出分析有代表性的监控指标，以及计算了特征向量的偏差使用PCA估算异常度表征运行状态并预测故障的可能性,
        并根据可靠性模型，动态调整指标和收集周期， 该方法可以有效的提高异常检测的准确性和及时性。  

###  Causes of Failure in Web Applications
    这篇可能有点古老，是2005年的文章  
    本报告调查了Web应用中failure的原因和普遍性。通过调查系统故障的案例研究和检查在cnet.com和eweek.com等技术网站上列出的网站中断事件来收集数据。
    这些研究表明，软件故障和人为错误约占故障的80%。
    该报告还包含一个附录，可快速查阅Web应用中观察到的常见故障。本附录列出了40多起实际站点停机事件，概述了如何检测这些故障、估计的停机时间以及随后的恢复操作