# kotlin-better-react（早期实验）

把 **better-react** 的更新模型（函数组件 + Hooks + Fiber 树）移植到 Kotlin 的实验，宿主壳用 Kotlin Multiplatform + Compose Multiplatform。

> 对应的是 better-react 这条 **React 式更新（组件级重渲染）** 路线；mve 的 Kotlin 移植（信号驱动、细粒度更新）在 [wy-helper-kotlin](https://github.com/wy2010344/wy-helper-kotlin)。

## 已移植的部分

- `org.breact.core`
  - `Fiber.kt`：Fiber 节点与 `EffectTag`（CREATE / UPDATE / EMPTY）
  - `Hook.kt`：函数组件的 Hook 调度（effect / memo 索引、父 Fiber 的 draft / revert）
  - `commitWork.kt`：两阶段提交的环境模型（`EnvModel` / `EnvInc`，commit 阶段才能提交变更）
  - `renderMapF.kt` / `renderOne.kt` / `renderFragment.kt`：渲染入口草稿
- `org.breact.helper` / `org.breact.radical`：Hooks 的 Kotlin 版本
  - `useState` / `useReducer` / `useEffect` / `useRef` / `useMemo` / `useCallback` / `useTransition` / `useVersion`
- `composeApp`：Android / Desktop(JVM) / iOS / WasmJS 多平台外壳

## 当前状态

**早期原型，未完成。** 内核与 Hooks 只有移植草稿，`composeApp` 的页面 (`App.kt`) 仍是 Compose 默认模板，尚未接到 `org.breact` 上，也没有演示页。保留仓库是为了记录这条路线在 Kotlin 上的尝试。

## 构建

用 IDE（Android Studio / IntelliJ）打开，或：

```bash
./gradlew :composeApp:wasmJsBrowserDevelopmentRun   # Web
./gradlew :composeApp:run                            # Desktop
```

## License

MIT
