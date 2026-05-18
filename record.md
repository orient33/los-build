1 init. 清华mirror
repo init -u https://mirrors.tuna.tsinghua.edu.cn/git/lineageOS/LineageOS/android.git -b lineage-23.2 --git-lfs
2 sync 
repo sync -c -j$(nproc) --force-sync --no-clone-bundle --no-tags
3 build
. build/envsetup.sh
breakfast marble //如果官方支持，会自动同步设备marble相关的代码
syncing repository to retrieve project.
...
...
4 ai修复了下marble设备树

breakfast marble成功

brunch marble
// webview.apk fail. git lfs pull 修复下. 继续编译
repo forall external/chromium-webview/prebuilt/arm64 -c 'git lfs install && git lfs pull'
brunch marble //done.


