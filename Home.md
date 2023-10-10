# 開発者向け
## 環境設定
本パッケージのクローンを行う。
```bash
mkdir -p ~/iron/leg_ws/src
cd ~/iron/leg_ws/src
git clone https://github.com/YumaMatsumura/QuadSim.git
cd ~/iron/leg_ws
colcon build
```

必要であれば、pre-commitのインストールを行う。
```bash
pip3 install pre-commit
```
初回は、pre-commitの初期化を行う。
```bash
pre-commit install
```

## コミット手順
まず、pre-commitを行い、コードのリントチェック及びフォーマットを行う。
```bash
pre-commit run -a
```

リントチェック及びフォーマットはpre-commitで行えるが、amentで行いたい場合、以下の手順で行う。
**cpplint**
```bash
ament_cpplint <パッケージあるいはファイルパス>
```
**clang-format**
```bash
ament_clang_format --config <.clang-formatのファイルパス> --reformat <フォーマとしたいファイルパス>
```

## CMakeLists.txt及びpackage.xmlの設定
`colcon test`時に、`ament_lint_auto`によりpackage.xmlで指定したものからリントチェックやテスト等を行う。  
デフォルトでは、`ament_lint_common`となっており、こちらは`ament_cmake_cppcheck`、`ament_cmake_flake8`、`ament_cmake_lint_cmake`、`ament_cmake_pep257`、`ament_cmake_uncrustify`、`ament_cmake_xmllint`、（`ament_cmake_copyright`、`ament_cmake_cpplint`）が含まれている。  
`ament_clang_format`と`ament_uncrustify`は排他的であり、衝突することがあるため、本パッケージではpre-commitに合わせて`ament_clang_format`を使用するようにする。  
設定方法は、package.xmlのtest_dependから`ament_lint_common`をコメントアウトし、一つ一つ`ament_cmake_xx`を指定するか、CMakeLists.txtから`ament_cmake_uncrustify`を除外するかで可能。
