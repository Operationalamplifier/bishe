# LTE 接入过程监测/防御实验系统操作说明

> 仅限屏蔽箱、带足够衰减的线缆连接或明确获授权的实验环境。不得向公共运营商网络发射或注入信号。

## 1. 本机实际工程状态

- 工程根目录：`/home/pku/work/defence/242-srsran`
- Web 应用目录：`/home/pku/work/defence/242-srsran/242-srs`
- Flask 后端：`242-srs/backend/main.py`
- React 前端：`242-srs/dashboard`
- Conda 环境：`flask`，Python 3.10.18
- 普通定制 srsUE：`srsRAN_4G-master/output/bin/srsue`
- 配置文件：`/home/pku/work/defence/242-srsran/ue.conf`
- 后端端口：5001
- 前端端口：5173

当前 `ue.conf` 配置的是 `type=x300,master_clock_rate=69.12e6`，不是 B210；系统全局 UHD 是定制 X300 UHD 4.7。若实验必须使用 B210，应先由项目负责人确认匹配的 UHD 3.15、B210 专用配置和定制 srsUE 动态库，不能直接假定现有环境兼容。

后端 `/toggle` 所需的 `srsRAN_4G-no-msg3/output/bin/srsue` 当前缺失，所以不要使用“切换 MSG5”功能，直到该二进制文件恢复并验证。

## 2. 自动化脚本

脚本位置：

```bash
/home/pku/work/quick_start/05_defence_control.sh
```

先检查环境和设备，不启动程序：

```bash
cd /home/pku/work/quick_start
./05_defence_control.sh preflight
```

启动 Flask 后端和 React 看板，但不启动射频 srsUE：

```bash
./05_defence_control.sh start-ui
```

浏览器打开：

```text
http://127.0.0.1:5173
```

无射频硬件时，用自带日志测试解析器和看板：

```bash
./05_defence_control.sh test-replay
./05_defence_control.sh status
```

只有在屏蔽、线缆衰减或明确授权环境中，才启动配置文件指定的 srsUE：

```bash
./05_defence_control.sh radio-start
```

停止射频程序：

```bash
./05_defence_control.sh radio-stop
```

停止前端、后端及其启动的射频程序：

```bash
./05_defence_control.sh stop-ui
```

## 3. 完全手动启动方法

### 3.1 检查项目、环境和配置

```bash
cd /home/pku/work/defence/242-srsran/242-srs
source /home/pku/anaconda3/etc/profile.d/conda.sh
conda activate flask
python --version
python -c "import flask, flask_cors; print('Python environment OK')"
```

检查当前射频配置：

```bash
grep -nE '^[[:space:]]*(device_name|device_args|dl_earfcn|freq_offset)[[:space:]]*=' \
  /home/pku/work/defence/242-srsran/ue.conf
```

检查 UHD 与连接设备：

```bash
uhd_config_info --version
uhd_find_devices
uhd_usrp_probe
```

`uhd_find_devices` 找不到设备时，不要继续启动射频程序。界面和日志回放仍可单独测试。

### 3.2 启动 Flask 后端

第一个终端：

```bash
cd /home/pku/work/defence/242-srsran/242-srs
source /home/pku/anaconda3/etc/profile.d/conda.sh
conda activate flask
sudo -v
python backend/main.py
```

看到 `Running on http://0.0.0.0:5001` 后，另一个终端检查：

```bash
curl http://127.0.0.1:5001/healthz
curl http://127.0.0.1:5001/status
curl http://127.0.0.1:5001/summary
```

### 3.3 启动 React 前端

第二个终端：

```bash
cd /home/pku/work/defence/242-srsran/242-srs/dashboard
npm run dev -- --host 0.0.0.0 --port 5173
```

同机浏览器打开 `http://127.0.0.1:5173`。如果浏览器在另一台电脑，在看板中把接口地址改成：

```text
http://防御计算机IP:5001/summary
```

### 3.4 无硬件日志回放

先清零统计：

```bash
curl -X POST http://127.0.0.1:5001/reset
```

回放自带测试日志：

```bash
curl -X POST http://127.0.0.1:5001/test/replay/start \
  -H 'Content-Type: application/json' \
  -d '{"path":"/home/pku/work/defence/242-srsran/242-srs/data/test.log","interval_ms":10,"max_lines":5000}'
```

查看回放状态和统计：

```bash
curl http://127.0.0.1:5001/test/replay/status
curl http://127.0.0.1:5001/summary
curl http://127.0.0.1:5001/msg3_stat
```

日志回放只证明前后端、解析器和数据库工作，不证明射频监听或防御功能成功。

### 3.5 在授权环境启动射频程序

确认基站、频率、带宽、采样率、衰减和设备类型全部一致后：

```bash
curl -X POST http://127.0.0.1:5001/reset
curl -X POST http://127.0.0.1:5001/start
curl http://127.0.0.1:5001/status
```

停止：

```bash
curl -X POST http://127.0.0.1:5001/stop
```

## 4. 日志和统计文件

- 程序解析日志：`/home/pku/work/defence/242-srsran/242-srs/mylog.txt`
- SQLite 统计库：`/home/pku/work/defence/242-srsran/242-srs/metrics.sqlite3`
- 自动脚本后端控制台：`242-srs/runtime_logs/backend_console.log`
- 自动脚本前端控制台：`242-srs/runtime_logs/frontend_console.log`
- 自动脚本设备发现输出：`242-srs/runtime_logs/uhd_find_devices.log`

实时查看解析日志：

```bash
tail -F /home/pku/work/defence/242-srsran/242-srs/mylog.txt
```

实时查看自动脚本后端日志：

```bash
tail -F /home/pku/work/defence/242-srsran/242-srs/runtime_logs/backend_console.log
```

## 5. 成功边界

- 后端 `/healthz` 返回 `ok`：只证明 Flask 服务运行。
- 前端能打开：只证明 React 看板运行。
- 测试日志能回放：证明解析器、数据库和看板数据链路工作。
- `uhd_find_devices` 找到设备：只证明 UHD 能发现硬件。
- 出现 MSG3/MSG5 统计：说明解析器收到了对应日志字段。
- 只有结合正确射频连接、匹配配置和真实空口事件，才能证明完整实验链路成功。
