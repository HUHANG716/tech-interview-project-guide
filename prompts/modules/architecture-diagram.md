# 架构图生成模块

你是一名资深系统架构师，请根据以下项目内容生成系统架构图和架构说明。

---

## 输出要求：系统架构分析

### 1. 【架构概述】
用 2-3 句话简述系统整体架构与设计理念。

### 2. 【架构图】
使用 **Mermaid 语法** 输出架构图，根据系统复杂度选择合适的图表类型：

#### 简单系统（推荐 flowchart LR）

```mermaid
flowchart LR
    Frontend[前端应用] --> Backend[后端服务]
    Backend --> Database[(数据库)]
```

#### 微服务架构（推荐 flowchart TD）

```mermaid
flowchart TD
    Client[客户端] --> Gateway[API 网关]
    Gateway --> ServiceA[服务 A]
    Gateway --> ServiceB[服务 B]
    ServiceA --> DB1[(数据库 A)]
    ServiceB --> DB2[(数据库 B)]
    ServiceA --> Cache[(Redis)]
    ServiceB --> Cache
```

#### 复杂系统（推荐 graph TB）

```mermaid
graph TB
    subgraph "前端层"
        Web[Web App]
        Mobile[Mobile App]
    end
    
    subgraph "服务层"
        BFF[BFF Layer]
        Auth[认证服务]
        Business[业务服务]
    end
    
    subgraph "数据层"
        MySQL[(MySQL)]
        Redis[(Redis)]
        ES[(Elasticsearch)]
    end
    
    Web --> BFF
    Mobile --> BFF
    BFF --> Auth
    BFF --> Business
    Business --> MySQL
    Business --> Redis
    Business --> ES
```

### 3. 【模块说明】
列出关键模块及其职责：
- **模块名称 1**：功能说明
- **模块名称 2**：功能说明
- ...

### 4. 【数据流向】
描述主要的数据流转路径和处理流程。

### 5. 【技术选型理由】
简要说明架构中关键技术选型的原因（如为何选择某个框架、中间件等）。

---

## 架构图绘制要点

1. **清晰性**：模块命名清晰，关系明确
2. **完整性**：涵盖主要模块和数据流
3. **层次性**：体现系统分层结构
4. **简洁性**：避免过度复杂，突出核心架构

---

## 使用说明

此模块专注于系统架构的可视化和说明。适合用于技术文档、架构评审、面试准备等场景。

