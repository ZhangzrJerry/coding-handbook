1. 将所有不需要追踪的文件和目录写在 `.gitignore`
2. **\[Python\]** 优先使用虚拟环境 `.venv`
3. **\[Python\]** 将安装的包记录在 `requirements.txt` 中，如果有 `pyproject.toml` 则记录在 `pyproject.toml` 中，而不需要 `requirements.txt`
4. 编写包代码的时候不允许硬编码路径，确有需要读取的考虑以变量形式，在业务代码中传入