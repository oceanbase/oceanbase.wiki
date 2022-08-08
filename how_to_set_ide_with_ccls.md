## Local client

here we highly recommand vscode with ccls plugins

## OB config
1. Get OceanBase from https://github.com/oceanbase/oceanbase.
2. copy following to your terminal to generate a executable script : `gen_compile_commands.sh`
```
touch gen_compile_commands.sh
echo -e "CURRENT_DIR=`pwd`
TARGET_FILE=compile_commands.json
./build.sh debug --init -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
mv build_debug/$TARGET_FILE $CURRENT_DIR
">~gen_compile_commands.sh
chmod +x gen_compile_commands.sh
```

3. build OB
```
cd code_path_of_oceanbase/
~/gen_compile_commands.sh
```