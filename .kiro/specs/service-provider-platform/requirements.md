# Requirements Document

## Introduction

本文档定义了家政服务平台服务端（服务老师端）App和小程序的功能需求。服务端主要面向服务老师（家政服务人员），提供订单管理、佣金结算、积分兑换、客户管理等核心功能。

## Glossary

- **Service_Provider**: 服务老师/服务人员，提供家政服务的工作人员
- **Customer**: 客户，使用家政服务的用户
- **Commission_System**: 佣金系统，处理分销佣金计算和结算
- **Virtual_Number_System**: 虚拟号系统，提供隐私保护的通话服务
- **Points_System**: 积分系统，管理服务老师的积分获取和兑换
- **Order_System**: 订单系统，管理服务订单的全生命周期
- **Contract_System**: 电子签合同系统，处理电子签约流程
- **Review_System**: 评价审核系统，管理客户评价的审核发布
- **Invoice_System**: 发票系统，处理发票开具申请
- **Sansao_Service**: 三嫂服务，特殊的家政服务类型（定金-面试-尾款流程）

## Requirements

### Requirement 1: 分销佣金管理

**User Story:** As a 服务老师, I want to 查看和管理我的分销佣金, so that 我能清楚了解我的收入情况并及时提现。

#### Acceptance Criteria

1. WHEN 客户通过服务老师的二维码下单成功 THEN THE Commission_System SHALL 记录该订单的佣金归属并关联到对应服务老师
2. WHEN 订单完成后满足T+1结算周期 THEN THE Commission_System SHALL 将佣金从待结算状态转为可提现状态
3. WHEN 服务老师查看佣金列表 THEN THE Commission_System SHALL 显示待结算佣金、可提现佣金和已提现佣金的明细
4. WHEN 服务老师申请提现 THEN THE Commission_System SHALL 验证可提现金额并创建提现申请记录
5. IF 提现申请金额超过可提现余额 THEN THE Commission_System SHALL 拒绝申请并提示余额不足

### Requirement 2: 客户充值权益与套餐消耗

**User Story:** As a 服务老师, I want to 查看客户的套餐消耗进度, so that 我能了解客户的服务使用情况并提供更好的服务。

#### Acceptance Criteria

1. WHEN 服务老师查看客户详情 THEN THE Order_System SHALL 显示客户当前套餐的总次数、已使用次数和剩余次数
2. WHEN 服务完成并确认 THEN THE Order_System SHALL 自动扣减客户套餐的对应服务次数
3. WHEN 客户套餐剩余次数低于阈值 THEN THE Order_System SHALL 向服务老师发送提醒通知
4. IF 客户套餐次数已用完 THEN THE Order_System SHALL 阻止新服务的确认并提示客户续费

### Requirement 3: VIP客户专属服务

**User Story:** As a 服务老师, I want to 识别VIP客户并提供专属服务, so that VIP客户能获得更优质的服务体验。

#### Acceptance Criteria

1. WHEN 服务老师查看客户列表 THEN THE Order_System SHALL 明显标识VIP客户并显示其专属客户经理信息
2. WHEN 服务老师查看VIP客户详情 THEN THE Order_System SHALL 显示该客户的专属版面设置和服务偏好
3. WHILE 服务VIP客户时 THE Service_Provider SHALL 能够查看该客户的专属客户经理联系方式

### Requirement 4: 备注栏多媒体上传

**User Story:** As a 服务老师, I want to 在订单备注中上传文字、图片和视频, so that 我能完整记录服务过程和客户需求。

#### Acceptance Criteria

1. WHEN 服务老师编辑订单备注 THEN THE Order_System SHALL 提供文字输入功能
2. WHEN 服务老师上传图片 THEN THE Order_System SHALL 支持多张图片上传并显示预览
3. WHEN 服务老师上传视频 THEN THE Order_System SHALL 支持视频上传并限制文件大小和格式
4. WHEN 备注保存成功 THEN THE Order_System SHALL 将备注内容与订单关联并支持后续查看
5. IF 上传文件超过大小限制 THEN THE Order_System SHALL 拒绝上传并提示文件过大

### Requirement 5: 虚拟号通话

**User Story:** As a 服务老师, I want to 通过虚拟号与客户通话, so that 我的真实电话号码得到保护。

#### Acceptance Criteria

1. WHEN 服务老师查看客户联系方式 THEN THE Virtual_Number_System SHALL 显示虚拟号而非真实号码
2. WHEN 服务老师拨打客户虚拟号 THEN THE Virtual_Number_System SHALL 建立通话连接并隐藏双方真实号码
3. WHEN 客户拨打服务老师虚拟号 THEN THE Virtual_Number_System SHALL 将通话转接到服务老师真实号码
4. WHEN 订单完成或取消后超过保护期 THEN THE Virtual_Number_System SHALL 解除虚拟号绑定关系

### Requirement 6: 客户归属管理

**User Story:** As a 服务老师, I want to 查看我的专属客户, so that 我能维护好与客户的长期关系。

#### Acceptance Criteria

1. WHEN 新客户通过服务老师渠道注册 THEN THE Order_System SHALL 将客户永久绑定到该服务老师名下
2. WHEN 服务老师查看客户列表 THEN THE Order_System SHALL 显示所有归属于该服务老师的客户
3. IF 服务老师退出平台 THEN THE Order_System SHALL 将其名下客户归属转移到公司名下
4. WHEN 查看客户详情 THEN THE Order_System SHALL 显示客户的直属人信息和绑定时间

### Requirement 7: 订单下单详情与佣金追踪

**User Story:** As a 服务老师, I want to 查看订单的下单来源和佣金分配, so that 我能了解每笔订单的佣金归属情况。

#### Acceptance Criteria

1. WHEN 服务老师查看订单详情 THEN THE Order_System SHALL 显示客户下单途径（扫码、链接、直接下单等）
2. WHEN 订单通过二维码下单 THEN THE Order_System SHALL 显示被扫描的二维码归属人信息
3. WHEN 订单完成结算 THEN THE Commission_System SHALL 将佣金分配给对应的二维码归属人
4. WHEN 服务老师查看佣金明细 THEN THE Commission_System SHALL 显示每笔佣金对应的订单信息和来源

### Requirement 8: 积分商城与兑换

**User Story:** As a 服务老师, I want to 使用工作积分兑换商品, so that 我的工作付出能获得额外回报。

#### Acceptance Criteria

1. WHEN 服务老师完成服务订单 THEN THE Points_System SHALL 根据服务类型和金额计算并发放积分
2. WHEN 服务老师查看积分商城 THEN THE Points_System SHALL 显示可兑换商品列表和所需积分
3. WHEN 服务老师兑换商品 THEN THE Points_System SHALL 扣减对应积分并创建兑换订单
4. WHEN 服务老师查看积分记录 THEN THE Points_System SHALL 显示积分获取和消耗的完整明细
5. IF 积分余额不足 THEN THE Points_System SHALL 拒绝兑换并提示积分不足

### Requirement 9: 客户评价审核

**User Story:** As a 服务老师, I want to 查看客户对我的评价, so that 我能了解服务质量并持续改进。

#### Acceptance Criteria

1. WHEN 客户提交评价 THEN THE Review_System SHALL 将评价标记为待审核状态
2. WHILE 评价处于待审核状态 THE Review_System SHALL 不向服务老师和其他用户展示该评价
3. WHEN 评价审核通过 THEN THE Review_System SHALL 将评价发布并通知服务老师
4. WHEN 服务老师查看评价列表 THEN THE Review_System SHALL 只显示已审核通过的评价
5. IF 评价审核不通过 THEN THE Review_System SHALL 不发布该评价并记录审核原因

### Requirement 10: 电子签合同

**User Story:** As a 服务老师, I want to 在线签署服务合同, so that 服务流程更加规范和便捷。

#### Acceptance Criteria

1. WHEN 客户下单需要签署合同 THEN THE Contract_System SHALL 生成电子合同并发送给客户签署
2. WHEN 合同需要服务老师签署 THEN THE Contract_System SHALL 向服务老师发送签署通知
3. WHEN 服务老师签署合同 THEN THE Contract_System SHALL 记录签署时间和签名信息
4. WHEN 合同双方签署完成 THEN THE Contract_System SHALL 将合同状态更新为已生效
5. WHEN 服务老师查看合同 THEN THE Contract_System SHALL 显示合同内容和签署状态

### Requirement 11: 发票开具

**User Story:** As a 服务老师, I want to 协助客户申请发票, so that 客户能获得正规的服务凭证。

#### Acceptance Criteria

1. WHEN 服务老师查看订单详情 THEN THE Invoice_System SHALL 显示该订单的发票申请状态
2. WHEN 客户申请发票 THEN THE Invoice_System SHALL 记录发票申请信息并进入开具流程
3. WHEN 发票开具完成 THEN THE Invoice_System SHALL 更新发票状态并通知客户
4. WHEN 服务老师查看发票记录 THEN THE Invoice_System SHALL 显示相关订单的发票开具情况

### Requirement 12: 延时费与增项管理

**User Story:** As a 服务老师, I want to 记录和申请延时费或增项费用, so that 额外的服务付出能得到合理补偿。

#### Acceptance Criteria

1. WHEN 服务超出预定时间 THEN THE Order_System SHALL 允许服务老师申请延时费
2. WHEN 服务老师申请延时费 THEN THE Order_System SHALL 记录延时时长和费用金额
3. WHEN 服务过程中产生增项 THEN THE Order_System SHALL 允许服务老师添加增项并说明原因
4. WHEN 延时费或增项申请提交 THEN THE Order_System SHALL 通知客户确认并更新订单金额
5. IF 客户拒绝延时费或增项 THEN THE Order_System SHALL 记录拒绝原因并保持原订单金额

### Requirement 13: 学员收费项目

**User Story:** As a 服务老师, I want to 查看和管理学员培训相关的收费项目, so that 我能了解培训费用和进度。

#### Acceptance Criteria

1. WHEN 服务老师查看学员收费项目 THEN THE Order_System SHALL 显示所有培训相关的收费项目列表
2. WHEN 服务老师查看收费详情 THEN THE Order_System SHALL 显示收费金额、缴费状态和缴费时间
3. WHEN 有新的收费项目产生 THEN THE Order_System SHALL 通知服务老师并显示缴费要求

### Requirement 14: 三嫂服务流程

**User Story:** As a 服务老师, I want to 参与三嫂服务的面试和签约流程, so that 我能完成特殊服务类型的全流程。

#### Acceptance Criteria

1. WHEN 客户预约三嫂服务并支付定金 THEN THE Order_System SHALL 创建预约记录并通知服务老师
2. WHEN 服务老师查看三嫂预约 THEN THE Order_System SHALL 显示预约时间、地点和客户信息
3. WHEN 线下面试完成 THEN THE Order_System SHALL 允许更新面试结果（通过/不通过）
4. WHEN 面试通过 THEN THE Order_System SHALL 通知客户支付尾款
5. WHEN 客户支付尾款完成 THEN THE Contract_System SHALL 生成电子合同并发起签署流程
6. IF 面试不通过 THEN THE Order_System SHALL 触发定金退款流程并关闭预约
