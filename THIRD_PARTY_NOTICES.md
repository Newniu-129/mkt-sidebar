# 第三方依赖

运行时：
- @lark-base-open/js-sdk 1.0.2：飞书官方前端SDK，发布包内LICENSE为MIT（package.json元数据标为ISC，存在差异）；以随包许可证为参考，见licenses/SDK-LICENSE.txt。
- SheetJS Community Edition 0.20.3：Excel读写，Apache-2.0；许可证见licenses/SheetJS-LICENSE.txt。

开发测试：Vite、TypeScript、tsx、playwright-core。完整版本和完整性校验见package-lock.json。

静态产物包含依赖代码，实际许可证以对应依赖发布包为准。npm audit --omit=dev检查结果见reports/dependency-audit.json；该结果不等于全面安全审计。

插件不在运行时从第三方CDN加载解析库，不配置模型API，不接分析上报服务。

## Unicode Unihan 15.1
© 2023 Unicode, Inc. Modified kMandarin first-reading data grouped by tone-free syllables; ü represented by v. See licenses/Unicode-LICENSE.txt.
