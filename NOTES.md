## 服务端安装
# 下载openpi
git clone --recurse-submodules https://github.com/Physical-Intelligence/openpi.git
创建一个临时的uv_envs环境来安装包管理工具conda和uv环境嵌套
conda create -n uv_envs python=3.10
conda activate uv_envs
pip install uv
cd openpi/  # 需要该目录下的：pyproject.toml
根据pyproject.toml安装项目依赖包
GIT_LFS_SKIP_SMUDGE=1 uv sync
# 启动模型服务server端
激活uv的conda环境
source ./.venv/bin/activate
uv run scripts/serve_policy.py --env LIBERO # 启动服务端监听，先用LIBERO来验证环境之后要换
## 客户端安装（仿真环境libero）
进入刚刚的虚拟环境
conda activate uv_envs
创建一个新的uv虚拟环境
cd openpi
uv venv --python 3.8 examples/libero/.venv
激活uv虚拟环境
source examples/libero/.venv/bin/activate
安装项目依赖包
uv pip sync examples/libero/requirements.txt third_party/libero/requirements.txt --extra-index-url https://download.pytorch.org/whl/cu113 --index-strategy=unsafe-best-match
安装客户端服务端通信用的
uv pip install -e packages/openpi-client
安装LIBERO本体
uv pip install -e third_party/libero
export PYTHONPATH=$PYTHONPATH:$PWD/third_party/libero
## 启动客户端推理
python examples/libero/main.py