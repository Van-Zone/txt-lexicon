# VanBot.Lexicon

手机词库（`.txt` 词库）引擎：把那类用固定语法写成的纯文本词库，解释成可跑在 [VanBot.Core](https://github.com/Van-Zone/VanBot.Core) 上的插件行为。

词库本身不是代码，是一份带触发词、条件、跳转和变量读写的文本。这个仓库负责把它读进来、跑起来、把状态存下去。

## 结构

```
lib/parser.js     词库解析：分段、触发词匹配、变量与表达式求值
lib/vm.js         执行器：一条消息进来后走判定、跳转、回复、改状态
lib/store.js      持久化：$读/$写/$键列表 落到磁盘，按群/按人分开
index.js          宿主插件：接框架事件、取词库、把结果发回去
build.mjs         打包成单文件 plugin/txt_host.js
plugin/txt_host.js  打包产物（框架只认 plugin/ts 下扁平的单文件）
test/             离线测试
```

解析和执行是分开的：`parser` 只把文本理解成结构，不认识 QQ、不发消息；`vm` 拿着结构在虚拟上下文里跑，所有副作用都通过回调和 store 出去。所以词库逻辑可以完全离线跑测试，不需要连上框架。

## 覆盖的语法块

开关机、菜单、签到、银行、违禁词、黑名单、禁言、打劫、今日老婆、装备，以及 `$读` / `$写` / `$键列表` 这类变量读写。这一组是 `test/simulate.mjs` 逐块验证过的范围。

## 打包

```
node build.mjs
```

出 `plugin/txt_host.js`。分发形态必须是单文件：框架的市场目录只扫 `plugin/ts` 下的扁平 `.js`，子目录不参与扫描，所以 `lib/` 在运行时是被打进去的，不是被 import 的。

## 装进框架

```
app/plugin/ts/txt_host.js     打包产物
app/plugin/txt/*.txt          词库（自备，纯数据，不会被当成插件加载）
```

运行期目录：

```
app/txt_host/数据/        $读/$写 的落地位置
app/txt_host/_config/     主人名单
app/txt_host/_state/      群列表缓存等运行状态
```

删掉这个插件对框架没有任何影响。

## 测试

```
node test/simulate.mjs <词库.txt>     离线把一份词库跑一遍，不连框架
node test/debug-one.mjs              单条消息调试
node test/smoke-bundle.mjs           打包产物能否被框架激活/停用
```

`simulate.mjs` 需要一个真实词库文件作输入，仓库里不带——词库是各自写的，做法是把 `<词库.txt>` 指向你自己的那份。`smoke-bundle.mjs` 需要在 `app/plugin/ts/` 这种布局下跑，因为它 import 的是同目录的打包产物。

## 范围

仓库不含任何现成词库。别人写的词库是别人的创作，各自的授权条件请自行确认。这里只提供解释器。

许可：[AGPL-3.0](LICENSE)。
