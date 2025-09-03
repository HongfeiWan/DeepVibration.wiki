# 数据预处理程序

本页面描述了DeepVibration项目中的MATLAB数据预处理程序，这些程序用于将V1725数据采集卡的原始二进制数据转换为可分析的格式。

## 概述

预处理程序位于`matlab/Preprocessor/`目录下，包含三个主要的MATLAB脚本，用于不同的数据处理需求：

1. **bin2rawpulse.m** - 提取原始脉冲数据
2. **bin2Qtime.m** - 提取时间数据和Q值
3. **bin2Qmaxtime.m** - 提取时间数据和最大值信息

## 程序1：bin2rawpulse.m

### 功能描述
该程序用于从V1725原始二进制数据文件中提取完整的原始脉冲数据，主要用于需要完整波形分析的场景。

### 主要特性
- **并行处理**：支持并行计算池，可同时处理多个文件
- **内存优化**：智能内存管理，支持分批保存大文件
- **灵活配置**：可配置是否保存原始脉冲数据
- **错误处理**：完善的错误处理和文件完整性检查

### 输入输出
- **输入**：V1725原始二进制数据文件（.bin格式）
- **输出**：MATLAB数据文件（.mat格式），包含原始脉冲数据和时间信息

### 可配置参数
```matlab
CHANNEL_NUMBER = 4;           % 处理的通道数量
EVENT_NUMBER = 10000;         % 每个文件的事件数量
MAX_WINDOWS = 30000;          % 时间窗口大小（120μs）
SAVE_OPTIONS.save_only_processed = false;  % 保存原始脉冲数据
```

### 保存选项
- `use_compression`: 是否使用压缩
- `save_in_batches`: 是否分批保存
- `batch_size`: 每批事件数
- `save_only_processed`: 是否只保存处理后的数据

## 程序2：bin2Qtime.m

### 功能描述
该程序专注于提取时间数据和Q值（电荷量），适用于只需要关键物理量而不需要完整波形的分析。

### 主要特性
- **Q值计算**：计算每个通道的电荷量积分
- **基线处理**：前沿和后沿基线计算
- **时间信息**：精确的时间戳记录
- **内存效率**：只保存必要的数据，节省存储空间

### 计算参数
```matlab
fit_start = 6000;             % 拟合开始时间
FIT_RANGE = 5500;             % 拟合范围
PED_RANGE_FP = 1000;          % 基线计算范围
Qp_RANDN = [900, 1800, 500, 3000];    % 积分范围下限
Qp_RANUP = [1500, 3000, 4500, 5500];  % 积分范围上限
```

### 输出数据
- `time_data`: 事件时间信息
- `q`: 全时间窗积分值
- 基线、最大值、最小值等关键参数

## 程序3：bin2Qmaxtime.m

### 功能描述
该程序是bin2rawpulse.m的简化版本，主要用于提取时间数据和最大值信息，适用于快速数据浏览和初步分析。程序跳过了复杂的Q值计算，专注于时间信息的提取和基本的数据结构保存。

### 主要特性
- **快速处理**：跳过复杂的Q值计算
- **时间提取**：专注于时间信息的提取
- **最大值检测**：记录每个通道的最大值
- **轻量级输出**：生成较小的输出文件
- **内存优化**：智能内存管理和分批保存

### 适用场景
- 数据质量快速检查
- 时间相关性分析
- 初步事件筛选
- 系统性能评估
- 大数据文件的快速浏览

### 详细工作原理

#### 第一阶段：程序初始化与配置
```matlab
% 1. 文件路径和运行参数设置
read_path = '/st0/share/data/raw_data/CEvNS_DZL_test_sanmen/20250520/';
save_path = '/st0/home/wanhf/raw_pulse';
RUN_Start_NUMBER = 1;         % 起始运行编号
RUN_End_NUMBER = 999;         % 结束运行编号

% 2. 核心参数配置
CHANNEL_NUMBER = 4;           % 只处理前4个通道
EVENT_NUMBER = 10000;         % 每个bin文件中的事件数
MAX_WINDOWS = 30000;          % 时间窗 120 μs

% 3. 保存选项配置
SAVE_OPTIONS = struct();
SAVE_OPTIONS.use_compression = false;       % 禁用压缩以加速保存
SAVE_OPTIONS.save_in_batches = false;       % 是否分批保存
SAVE_OPTIONS.batch_size = 1000;             % 每批事件数
SAVE_OPTIONS.save_only_processed = false;   % 是否只保存处理后的数据
```

#### 第二阶段：并行计算池启动
```matlab
% 尝试启动并行计算池以提高处理效率
try
    if isempty(gcp('nocreate'))
        parpool('local');           % 创建本地并行池
    end
    use_parallel = true;
    fprintf('使用并行计算处理数据\n');
catch ME
    use_parallel = false;           % 如果失败则回退到串行处理
    fprintf('无法启动并行计算池，将使用串行处理: %s\n', ME.message);
end
```

#### 第三阶段：主程序循环
程序根据并行计算池的可用性选择处理方式：
- **并行处理**：使用`parfor`循环同时处理多个文件
- **串行处理**：使用普通`for`循环顺序处理文件

```matlab
if use_parallel
    parfor i = RUN_Start_NUMBER:RUN_End_NUMBER
        % 并行处理多个文件
        run_filename = sprintf('%s%sFADC_RAW_Data_%d.bin', read_path, filename_input, i);
        process_single_file_optimized(run_filename, CHANNEL_NUMBER, EVENT_NUMBER, SAVE_OPTIONS, save_path);
    end
else
    for i = RUN_Start_NUMBER:RUN_End_NUMBER
        % 串行处理文件
        run_filename = sprintf('%s%sFADC_RAW_Data_%d.bin', read_path, filename_input, i);
        process_single_file_optimized(run_filename, CHANNEL_NUMBER, EVENT_NUMBER, SAVE_OPTIONS, save_path);
    end
end
```

#### 第四阶段：单个文件处理函数

##### 4.1 文件打开与Run Header读取
```matlab
function process_single_file_optimized(run_filename, CHANNEL_NUMBER, EVENT_NUMBER, SAVE_OPTIONS, save_path)
    % 1. 打开二进制文件
    fid = fopen(run_filename, 'r');
    if fid == -1
        error('Failed to open file: %s', run_filename);
    end
    
    % 2. 读取Run Header信息（文件头信息）
    pstt = fread(fid, 1, 'double');                    % Program Start Time
    V1725_1_DAC = fread(fid, 16, 'uint32');           % 16通道DAC值
    V1725_1_twd = fread(fid, 1, 'uint32');            % Time Window大小
    V1725_1_pretg = fread(fid, 1, 'uint32');          % Pre Trigger设置
    V1725_1_opch = fread(fid, 1, 'uint32');           % 打开的通道数
    rstt = fread(fid, 1, 'double');                    % Run Start Time
```

##### 4.2 数据结构预分配
```matlab
    % 3. 预分配事件数据结构数组
    idevt = zeros(1, EVENT_NUMBER);                    % 事件ID
    trig = zeros(1, EVENT_NUMBER);                     % 触发记录
    time = zeros(1, EVENT_NUMBER);                     % 时间信息
    deadtime = zeros(1, EVENT_NUMBER);                 % 死时间
    
    % 4. 预分配事件头信息数组
    hit_pat_array = zeros(EVENT_NUMBER, 1);            % 触发模式
    v1729_tg_rec_array = zeros(EVENT_NUMBER, 1);      % V1729触发记录
    evt_endtime_array = zeros(EVENT_NUMBER, 1);        % 事件结束时间
    v1725_1_tgno_array = zeros(EVENT_NUMBER, 1);      % V1725-1触发编号
    v1725_1_tag_array = zeros(EVENT_NUMBER, 1);       % V1725-1标签
    
    % 5. 根据保存选项决定是否保存原始脉冲数据
    if SAVE_OPTIONS.save_only_processed
        channel_data = [];                              % 不保存原始脉冲
        time_data = zeros(EVENT_NUMBER, 1);
    else
        channel_data = zeros(V1725_1_twd, CHANNEL_NUMBER, EVENT_NUMBER, 'uint16');
        time_data = zeros(EVENT_NUMBER, 1);
    end
```

##### 4.3 事件数据读取循环
```matlab
    % 6. 第一遍循环：读取所有事件的数据
    actual_events = 0;
    for j = 1:EVENT_NUMBER
        % 检查文件结束
        if feof(fid)
            fprintf('警告：文件在事件 %d 处结束，实际读取了 %d 个事件\n', j, actual_events);
            break;
        end
        
        % 读取Event Header（事件头信息）
        hit_pat_data = fread(fid, 1, 'uint32');        % Hit_pat
        v1729_tg_rec_data = fread(fid, 1, 'uint32');   % V1729_tg_rec
        evt_endtime_data = fread(fid, 1, 'uint32');    % Evt_endtime
        v1725_1_tgno_data = fread(fid, 1, 'uint32');  % V1725_1_tgno
        v1725_1_tag_data = fread(fid, 1, 'uint32');   % V1725_1_tag
        
        % 存储事件头信息
        hit_pat_array(j) = hit_pat_data;
        v1729_tg_rec_array(j) = v1729_tg_rec_data;
        evt_endtime_array(j) = evt_endtime_data;
        v1725_1_tgno_array(j) = v1725_1_tgno_data;
        v1725_1_tag_array(j) = v1725_1_tag_data;
        
        % 读取每个通道的脉冲数据
        for k = 1:16  % 需要读取所有16个通道（即使只处理前4个）
            channel_data_temp = fread(fid, V1725_1_twd, 'uint16');
            if isempty(channel_data_temp)
                fprintf('警告：文件在事件 %d 通道 %d 处结束\n', j, k);
                break;
            end
            % 只保存前4个通道的数据
            if k <= CHANNEL_NUMBER && ~SAVE_OPTIONS.save_only_processed
                channel_data(:, k, j) = channel_data_temp;
            end
        end
        
        % 计算时间信息（后续会加上pstt）
        time_with_pstt = (evt_endtime_data / 1000);    % 转换为秒
        time_data(j) = time_with_pstt;
        
        actual_events = actual_events + 1;
    end
```

##### 4.4 数组大小调整
```matlab
    % 7. 根据实际读取的事件数调整数组大小
    if actual_events < EVENT_NUMBER
        EVENT_NUMBER = actual_events;
        fprintf('实际读取的事件数：%d\n', EVENT_NUMBER);
        
        % 调整所有数组大小以匹配实际事件数
        hit_pat_array = hit_pat_array(1:actual_events);
        v1729_tg_rec_array = v1729_tg_rec_array(1:actual_events);
        evt_endtime_array = evt_endtime_array(1:actual_events);
        v1725_1_tgno_array = v1725_1_tgno_array(1:actual_events);
        v1725_1_tag_array = v1725_1_tag_array(1:actual_events);
        if ~SAVE_OPTIONS.save_only_processed
            channel_data = channel_data(:, :, 1:actual_events);
        end
        time_data = time_data(1:actual_events);
        
        % 重新初始化主要数组
        idevt = idevt(1:EVENT_NUMBER);
        trig = trig(1:EVENT_NUMBER);
        time = time(1:EVENT_NUMBER);
        deadtime = deadtime(1:EVENT_NUMBER);
    end
    
    % 关闭文件
    fclose(fid);
```

##### 4.5 事件数据处理
```matlab
    % 8. 第二遍循环：处理所有事件（串行处理，避免parfor内部嵌套问题）
    for j = 1:EVENT_NUMBER
        % 获取预读取的事件头信息
        Hit_pat = hit_pat_array(j);
        V1729_tg_rec = v1729_tg_rec_array(j);
        Evt_endtime = evt_endtime_array(j);
        V1725_1_tgno = v1725_1_tgno_array(j);
        V1725_1_tag = v1729_tg_rec_array(j);
        
        % 计算V1725时间信息
        TTTV1725 = bitand(uint32(V1725_1_tag), uint32(0x7FFFFFFF));  % 位运算提取时间
        TimeV1725 = 10 * double(TTTV1725);                           % 转换为纳秒
        
        % 存储事件信息
        idevt(j) = EVENT_NUMBER * 0 + j;                             % 事件ID
        trig(j) = V1725_1_tgno;                                      % 触发编号
        time(j) = Evt_endtime / 1000;                                % 时间（秒）
        deadtime(j) = 0;                                              % 死时间（设为0）
        
        % 处理每个通道的数据
        for k = 1:CHANNEL_NUMBER
            if SAVE_OPTIONS.save_only_processed
                % 如果只保存处理后的数据，创建占位符
                V1725_1_pulse = zeros(V1725_1_twd, 1, 'uint16');
            else
                % 使用预读取的脉冲数据
                V1725_1_pulse = channel_data(:, k, j);
            end
            
            % 确保数据是列向量
            if size(V1725_1_pulse, 1) == 1
                V1725_1_pulse = V1725_1_pulse';
            end
            
            % 注意：所有Q值计算都被注释掉了，只保留原始波形读取和时间计算
            % 这是该程序与bin2Qtime.m的主要区别
        end
    end
```

##### 4.6 时间数据更新
```matlab
    % 9. 更新时间数据（加上程序开始时间）
    time_data = time_data + pstt;
```

#### 第五阶段：数据保存

##### 5.1 文件保存准备
```matlab
    % 10. 准备保存文件
    [~, filename, ~] = fileparts(run_filename);
    base_filename = fullfile(save_path, sprintf('%s_processed', filename));
    
    % 确保保存目录存在
    if ~exist(save_path, 'dir')
        mkdir(save_path);
        fprintf('创建保存目录: %s\n', save_path);
    end
```

##### 5.2 文件大小估算
```matlab
    % 11. 估算文件大小
    if ~SAVE_OPTIONS.save_only_processed
        % 计算估算大小：uint16=2字节, double=8字节
        estimated_size_GB = (numel(channel_data) * 2 + numel(time_data) * 8) / (1024^3);
        fprintf('估算文件大小: %.2f GB\n', estimated_size_GB);
        
        % 大文件警告和建议
        if estimated_size_GB > 1 && ~SAVE_OPTIONS.save_in_batches
            fprintf('警告：文件较大，建议启用分批保存以提高稳定性\n');
            fprintf('可以设置 SAVE_OPTIONS.save_in_batches = true\n');
        end
    end
```

##### 5.3 保存策略选择
程序提供两种保存策略：

**分批保存模式**：
```matlab
if SAVE_OPTIONS.save_in_batches
    % 计算批次数
    num_batches = ceil(EVENT_NUMBER / SAVE_OPTIONS.batch_size);
    fprintf('将数据分为 %d 批保存\n', num_batches);
    
    for batch_idx = 1:num_batches
        start_idx = (batch_idx - 1) * SAVE_OPTIONS.batch_size + 1;
        end_idx = min(batch_idx * SAVE_OPTIONS.batch_size, EVENT_NUMBER);
        
        % 准备批次数据
        batch_filename = sprintf('%s_batch_%d_of_%d.mat', base_filename, batch_idx, num_batches);
        if ~SAVE_OPTIONS.save_only_processed
            batch_channel_data = channel_data(:, :, start_idx:end_idx);
        else
            batch_channel_data = [];
        end
        batch_time_data = time_data(start_idx:end_idx);
        
        % 保存批次数据
        if SAVE_OPTIONS.use_compression
            save(batch_filename, 'batch_channel_data', 'batch_time_data', '-v7.3', '-nocompression');
        else
            save(batch_filename, 'batch_channel_data', 'batch_time_data', '-v7.3');
        end
        
        fprintf('批次 %d/%d 保存完成\n', batch_idx, num_batches);
    end
```

**一次性保存模式**：
```matlab
else
    % 一次性保存所有数据
    if ~SAVE_OPTIONS.save_only_processed
        % 保存完整数据（使用v7.3格式支持>2GB文件）
        if SAVE_OPTIONS.use_compression
            save(sprintf('%s.mat', base_filename), 'channel_data', 'time_data', '-v7.3', '-nocompression');
        else
            save(sprintf('%s.mat', base_filename), 'channel_data', 'time_data', '-v7.3');
        end
        fprintf('保存完成，耗时: %.2f秒\n', toc);
    else
        % 只保存时间数据
        if SAVE_OPTIONS.use_compression
            save(sprintf('%s_time_only.mat', base_filename), 'time_data', '-v7.3', '-nocompression');
        else
            save(sprintf('%s_time_only.mat', base_filename), 'time_data', '-v7.3');
        end
        fprintf('时间数据保存完成，耗时: %.2f秒\n', toc);
    end
end
```

##### 5.4 文件大小信息显示
```matlab
    % 12. 显示最终文件大小信息
    if SAVE_OPTIONS.save_in_batches
        % 显示每个批次文件的大小
        for batch_idx = 1:num_batches
            batch_filename = sprintf('%s_batch_%d_of_%d.mat', base_filename, batch_idx, num_batches);
            if exist(batch_filename, 'file')
                fileInfo = dir(batch_filename);
                fileSizeMB = fileInfo.bytes / (1024^2);
                fprintf('批次 %d 文件大小: %.2f MB\n', batch_idx, fileSizeMB);
            end
        end
    else
        % 显示单个文件的大小
        if ~SAVE_OPTIONS.save_only_processed
            filename_to_check = sprintf('%s.mat', base_filename);
        else
            filename_to_check = sprintf('%s_time_only.mat', base_filename);
        end
        
        if exist(filename_to_check, 'file')
            fileInfo = dir(filename_to_check);
            fileSizeGB = fileInfo.bytes / (1024^3);
            fprintf('文件大小: %.2f GB\n', fileSizeGB);
        end
    end
    
    fprintf('数据保存完成！\n');
end
```

### 关键设计特点

#### 1. 双阶段处理策略
- **第一阶段**：读取所有事件数据到内存
- **第二阶段**：处理事件数据并保存

#### 2. 内存优化设计
- 预分配数组大小避免动态扩展
- 支持分批保存大文件
- 智能内存清理和释放

#### 3. 错误处理机制
- 文件完整性检查
- 内存不足警告
- 文件大小估算和建议

#### 4. 灵活保存选项
- 支持压缩/非压缩保存
- 分批/一次性保存选择
- 原始脉冲数据可选保存

### 与bin2Qtime.m的区别

| 特性 | bin2Qmaxtime.m | bin2Qtime.m |
|------|----------------|-------------|
| Q值计算 | ❌ 已注释 | ✅ 完整计算 |
| 基线处理 | ❌ 已注释 | ✅ 前沿/后沿基线 |
| 最大值检测 | ❌ 已注释 | ✅ 完整检测 |
| 积分计算 | ❌ 已注释 | ✅ 多种积分方式 |
| 处理速度 | 🚀 快速 | 🐌 较慢 |
| 输出大小 | 📦 较小 | 📦 较大 |
| 适用场景 | 🔍 快速检查 | 🔬 深度分析 |

## 通用配置

### 文件路径设置
```matlab
read_path = '/st0/share/data/raw_data/CEvNS_DZL_test_sanmen/20250520/';
save_path = '/st0/home/wanhf/raw_pulse';
filename_input = '20250520_CEvNS_DZL_sm_pre10000_tri10mV_...';
```

### 运行参数
```matlab
RUN_Start_NUMBER = 1;         % 起始运行编号
RUN_End_NUMBER = 999;         % 结束运行编号
```

## 使用方法

### 基本使用
1. 修改文件路径和文件名参数
2. 设置运行编号范围
3. 配置保存选项
4. 运行程序

### 并行处理
程序会自动尝试启动并行计算池：
```matlab
try
    if isempty(gcp('nocreate'))
        parpool('local');
    end
    use_parallel = true;
catch ME
    use_parallel = false;
end
```

### 错误处理
每个程序都包含完善的错误处理机制：
- 文件完整性检查
- 内存不足警告
- 文件大小估算
- 批处理建议

## 性能优化

### 内存管理
- 预分配数组大小
- 分批处理大文件
- 智能内存清理

### 并行计算
- 多文件并行处理
- 本地并行池支持
- 负载均衡

### 存储优化
- 支持v7.3格式（>2GB文件）
- 可选压缩选项
- 分批保存选项

## 注意事项

1. **文件大小**：原始脉冲数据文件可能很大，注意磁盘空间
2. **内存需求**：处理大量事件时需要足够的内存
3. **路径设置**：确保输入输出路径正确且可访问
4. **MATLAB版本**：建议使用MATLAB 2020a或更高版本
5. **并行工具箱**：并行处理需要Parallel Computing Toolbox

## 扩展功能

这些预处理程序可以进一步扩展：
- 添加更多物理量计算
- 集成机器学习预处理
- 支持更多数据格式
- 添加数据质量评估
- 集成可视化功能
