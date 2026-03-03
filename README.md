# demo1
graph TD
    %% 表现层/交互端
    subgraph Layer_Interface [表现层 / 交互端]
        Client["现场客户端 (Client)<br/>交互、接收报告/故障告警"]
        RemoteOM["远控运维系统<br/>接收故障信息"]
    end

    %% 核心业务层
    subgraph Layer_Business [核心业务层]
        CoreSystem["AI+设备业务系统 (核心中心)<br/>数据路由、故障监控、信息推送"]
    end

    %% AI与知识服务层
    subgraph Layer_AI [AI 与知识服务层]
        Inference["在线推理系统<br/>生成分析推理报告"]
        TDS_KB["TDS 知识库<br/>运维信息问答服务"]
    end

    %% 数据层
    subgraph Layer_Data [数据层]
        DeviceDB["各个工厂设备点位数据库<br/>设备信号点位数据"]
    end

    %% 数据流向与逻辑连接
    
    %% 设备数据读取
    DeviceDB -->|读取信号点| CoreSystem
    DeviceDB -->|读取点位数据| Inference

    %% 业务系统与AI/知识库交互
    CoreSystem -->|1.故障信息| Inference
    Inference -->|2.推理报告| CoreSystem
    CoreSystem <-->|运维问答| TDS_KB

    %% 业务系统与客户端/运维系统交互
    CoreSystem <-->|问答、定时报告、故障推送| Client
    CoreSystem -->|故障告警推送| RemoteOM

    %% 样式美化
    style CoreSystem fill:#f96,stroke:#333,stroke-width:2px
    style Layer_Interface fill:#e1f5fe,stroke:#01579b
    style Layer_Business fill:#fff3e0,stroke:#ef6c00
    style Layer_AI fill:#f3e5f5,stroke:#7b1fa2
    style Layer_Data fill:#e8f5e9,stroke:#2e7d32
