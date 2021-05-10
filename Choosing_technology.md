## 技术选型

### PWA

PWA（Progressive web apps，渐进式 Web 应用）是一种普通网页或网站架构起来的网络应用程序，但它可以以传统应用程序或原生移动应用程序形式展示给用户。这种应用程序形态视图将目前最为现代化的浏览器提供的功能与移动设备的体验优势相结合。 （参考文献：https://zh.wikipedia.org/wiki/%E6%B8%90%E8%BF%9B%E5%BC%8F%E7%BD%91%E7%BB%9C%E5%BA%94%E7%94%A8%E7%A8%8B%E5%BA%8F）

不同于中国大陆一些“互不联网公司”推出的私有格式的“小程序”，PWA 的用户无需烦心使用什么 APP ，仅需使用现代浏览器即可使用。 PWA 适配电脑、手机、平板等其他常用设备在内的多种浏览环境，带来多端一致的使用体验。不同于传统 Web 需要全程联网， PWA 可以离线或网络情况较差的环境下工作。对于移动设备用户来说，PWA 可以被保存到他们的系统桌面，带来更接近原生应用的交互体验与导航，此外仅需一个 URL 即可实现应用的共享与保存，无需复杂的安装步骤。除了上述种种， PWA 还有着使用保持最新版本、由 HTTPS 带来的安全性等特性。

### 前端

#### Vue CLI

Vue CLI 是一个基于 Vue.js 进行快速开发的完整系统，支持 PWA 。使用 Vue CLI ，将利于我们减少无用代码数，提升代码复用率。

#### MDUI 框架

MDUI 是一款基于 Google Material Design 设计语言的前端框架。它移动优先，可适配所有屏幕；使用纯 JavaScript 编写，没有任何依赖；包含了 Material Design 的19种主色主题、16种强调色主题以及1种夜间主题。MDUI 有着 齐全的文档，甚至还贴心地翻译了 Material Design 设计文档，使用 MDUI ，可以方便快捷地打造出由 Material Design 带来的、有着一致用户体验的网页或应用。

### 后端

#### Lumen 框架

后端采用基于 PHP 的 Lumen 框架。它是一个“微框架”，基于 Laravel 组件构建，其诞生的目的是更快的执行速度，它是目前所有微框架中速度最快的一个——甚至明显快于同类框架，例如 Silex。和其他微框架不同的是，Lumen 能够让你利用 Laravel 框架的强大功能，例如  路由（routing）、依赖注入（dependency injection）、Eloquent  ORM、数据库迁移（migrations）、队列任务（queued jobs），甚至定时指令（scheduled commands）。使用基于 Laravel 组件构建的 Lumen，开发人员能够迅速对接数据库并完成后端程序的开发。

