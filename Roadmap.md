
# Future

* [ ] Enhanced VDOM scheduler for better perceived performance.
* [ ] Built-in VDOM windowing support.
* [ ] New CLI testing command dedicated for unit tests.
* [ ] Zero configuration code splitting based on build time rendering heuristics for the critical path.
* [ ] Dojo application dashboard, building on the existing dojo bundle analyzer.
* [ ] Dojo browser development tools.
* [ ] Creating widgets using a functional pattern.
* [ ] Server side rendering support for Dojo.

# 6.0.0 (Q2 2019)

* [ ] Dojo Labs. Early access to future and experimental Dojo features.
* [ ] Abstraction built on `@dojo/framework/stores` for working with resources [(labs#2)](https://github.com/dojo/labs/issues/2)
* [ ] Dynamic path registration for build time rendering [(webpack-contrib#134)](https://github.com/dojo/webpack-contrib/issues/134)
* [ ] New widget library target for `@dojo/cli-build-widget` [(cli-build-widget#35)](https://github.com/dojo/cli-build-widget/issues/35).
* [ ] Serving gzip by default when using `serve` options [(cli-build-app#254)](https://github.com/dojo/cli-build-app/issues/254)
* [ ] Support minimatch/globs for matching source files in the `.dojorc` bundling configuration [(cli-build-app#250)](https://github.com/dojo/cli-build-app/issues/250)
* [ ] Automatically register known framework injectors [(framework#285)](https://github.com/dojo/framework/issues/285)
* [ ] Built-in method for mocking/replacing shim modules [(framework#275)](https://github.com/dojo/framework/issues/275)
* [ ] Suite of provider widgets for working with generic, theme and i18n injectors ([framework#225](https://github.com/dojo/framework/issues/258) & [framework#257](https://github.com/dojo/framework/issues/257) & [framework#256](https://github.com/dojo/framework/issues/256))
* [ ] Replacing `w()` with a factory function for better inference of widget properties [(framework#267)](https://github.com/dojo/framework/issues/267)
* [ ] Improving the consistency of `@dojo/shim` [(framework#279)](https://github.com/dojo/framework/issues/279)
* [ ] Merge `@dojo/framework/core` and `@dojo/framework/widget-core` into core [(framework#280)](https://github.com/dojo/framework/issues/280)
* [x] Direct object manipulation support for state updates in `@dojo/framework/stores` [(framework#40)](https://github.com/dojo/framework/issues/40)
* [x] Pluggable state management for `@dojo/framework/stores` [(framework#48)](https://github.com/dojo/framework/issues/48)

# 5.0.0 (28th Jan 2019) ✅

* [x] Extended TypeScript support for 3.2.x.
* [x] Improved runtime and build support for using polyfills.
* [x] Assertion templates for testing complex widgets.
* [x] `before` and `after` middleware for stores.
* [x] Extended support in Build Time Rendering for `StateHistory` routing.
* [x] Dojo Blocks - Node.js execution during build time rendering.
* [x] Consolidated `watch` option for build app command that supports automatic refreshing the browser.

# 4.0.0 (15th Oct 2018) ✅

## Framework

* [x] Upgrade to be forwards compatible with TypeScript 2.6 through to 3.0 [(#66)](https://github.com/dojo/framework/pull/66)
* [x] Dragon: New VDOM engine [(#58)](https://github.com/dojo/framework/pull/58)
  * [x] Support lazy loading widgets directly with w() [(#69)](https://github.com/dojo/framework/pull/69)
* [x] Consolidate existing dojo/framework/core modules [(#53)](https://github.com/dojo/framework/pull/53)
* [x] Functional approach to defining a routing outlet [(#63)](https://github.com/dojo/framework/pull/63)
* [x] ActiveLink in Routing [(#33)](https://github.com/dojo/framework/pull/33)
* [x] Decorator to implicitly call invalidate for a widget on setting a property [(#75)](https://github.com/dojo/framework/pull/75)
* [x] Local storage middleware for Stores [(#65)](https://github.com/dojo/framework/pull/65)
* [x] StoreProvider component to inject the store into an application [(#77)](https://github.com/dojo/framework/pull/77)

## CLI

* [x] Zero configuration, route-based code splitting [(#122)](https://github.com/dojo/cli-build-app/issues/122)
* [x] Support static resources in build commands [(#130)](https://github.com/dojo/cli-build-app/pull/130) & [(#131)](https://github.com/dojo/cli-build-app/pull/131)
* [x] Externals support for build app command [(#31)](https://github.com/dojo/cli-build-app/pull/31)
* [x] Theme build command [(#1)](https://github.com/dojo/cli-build-theme/issues/1)
* [x] .dojorc validation [(#241)](https://github.com/dojo/cli/issues/241)
* [ ] ~Ability to save arguments from cli to .dojorc~ [(#211)](https://github.com/dojo/cli/issues/211)
* [x] Update postcss-cssnext to postcss-preset-env [(#139)](https://github.com/dojo/cli-build-app/pull/139)

## Widgets & Themes

* [ ] ~Leverage @dojo/scripts for widgets and themes~
* [x] Process themes through PostCSS/css-modules for distributable and continue to deliver the source CSS
* [ ] ~Revisit api consistency and document approaches for widgets~
* [ ] ~New Widgets~
  * [ ] ~Input Chip~
  * [ ] ~Date picker~
  * [ ] ~Snackbar~
  * [ ] ~Menu~
  * [ ] ~Card~

## Community

* [x] Resolves typings issues when using codesandbox with Dojo
* [x] Fix theming support for dojo/widgets on codesandbox
* [ ] ~Enable TSX to be used on codesandbox with Dojo~

# 3.0.0 (Jul 2018) ✅

* [x] Consolidation of core packages (`@dojo/shim`, `@dojo/has`, `@dojo/core`, `@dojo/i18n`, `@dojo/widget-core`, `@dojo/routing`, `@dojo/stores` & `@dojo/test-extras`) into single [`@dojo/framework`](https://github.com/dojo/framework) package
* [x] Evergreen builds by default with `@dojo/cli-build-app` [(#111)](https://github.com/dojo/cli-build-app/pull/111)

# 2.0.0 (May 2018) ✅

* [x] Breaking changes
  * [x] `dojo/widget-core` [Functional Factory Injector](https://github.com/dojo/widget-core/pull/910)
  * [x] `dojo/widgets` [Rename widget id properties](https://github.com/dojo/widgets/pull/530)
* [x] Bug fixes from release candidates
  * [x] Lock on pre-Node.js 10.0 for this release due to breaking changes in Node.js 10.0
  * [x] `dojo/cli` [Dojo build test return code](https://github.com/dojo/cli/issues/209)
  * [x] `dojo/cli` [Preserve `.dojorc` arguments as defaults](https://github.com/dojo/cli/issues/210)
  * [x] `dojo/cli` [CLI extension discovery with private npm registries](https://github.com/dojo/cli/issues/218)
  * [x] `dojo/cli-build-app` [Do not end the process while serving](https://github.com/dojo/cli-build-app/pull/84)
  * [x] `dojo/core` [Make test request using currently active protocol](https://github.com/dojo/core/pull/388)
  * [x] `dojo/core` [Move createHandle's destroy from context to a flag](https://github.com/dojo/core/pull/391)
  * [x] `dojo/widget-core` [Execute animations for nodes when a widget is added or removed](https://github.com/dojo/widget-core/pull/920)
  * [x] `dojo/widget-core` [vdom issues with selecting insert before and rendering widgets after they have been destroyed](https://github.com/dojo/widget-core/pull/921)
  * [x] `dojo/widgets` [Improve SplitPane behavior](https://github.com/dojo/widgets/issues/536)
  * [x] `dojo/widgets` [Making .outputTooltip class on slider themable](https://github.com/dojo/widgets/pull/540)
  * [x] `dojo/widgets` [Various Calendar improvements](https://github.com/dojo/widgets/pull/543)
  * [x] `dojo/widgets` [Dialog focus handling](https://github.com/dojo/widgets/pull/548)
  * [x] `dojo/widgets` [Clean up Custom Element decorators](https://github.com/dojo/widgets/pull/549)
* [x] Documentation refinements
* [x] Enhancements
  * [x] `dojo/cli` [Override yargs help output with custom help renderer](https://github.com/dojo/cli/pull/229)
  * [x] `dojo/widget-core` [ResizeObserver meta](https://github.com/dojo/widget-core/issues/618)
  * [x] `dojo/widget-core` [Reference check dom nodes for vnodes created using the dom() pragma](https://github.com/dojo/widget-core/pull/918)
  * [x] `dojo/widget-core` [Allow widget i18n bundles to be overridden](https://github.com/dojo/widget-core/pull/902)

# Release Candidate 2 (Mar 2018) ✅

* [x] Bug fixes from Release Candidate 1
  * [x] `dojo/cli` [Dojo build test return code](https://github.com/dojo/cli/issues/209)
  * [x] `dojo/cli` [Preserve `.dojorc` arguments as defaults](https://github.com/dojo/cli/issues/210)
  * [x] `dojo/cli` [CLI extension discovery with private npm registries](https://github.com/dojo/cli/issues/218)
  * [x] `cli-build-app` [Use registry transformer](https://github.com/dojo/cli-build-app/pull/79)
  * [x] `dojo/cli-build-widget` [Enums and non-legacy builds](https://github.com/dojo/cli-build-widget/issues/14)
  * [x] `dojo/cli-create-widget` [Separator in import](https://github.com/dojo/cli-create-widget/issues/15)
  * [x] `dojo/cli-test-intern` [Error when ejecting an app](https://github.com/dojo/cli-test-intern/issues/101)
  * [x] `dojo/core` [Forward compatibility with TS 2.7](https://github.com/dojo/core/pull/384)
  * [x] `dojo/loader` [Don't leak global defintions](https://github.com/dojo/loader/pull/155)
  * [x] `dojo/routing` [Type the `nav` routing event](https://github.com/dojo/routing/issues/132)
  * [x] `dojo/stores` [Type the `StoreContainer` directly](https://github.com/dojo/stores/issues/165)
  * [x] `dojo/webpack-contrib` [Automatic lazy load of widgets per .dojorc](https://github.com/dojo/webpack-contrib/issues/19)
  * [x] `dojo/webpack-contrib` [Fix module path for lookup in registry transformer](https://github.com/dojo/webpack-contrib/pull/45)
  * [x] `dojo/widget-core` [Improve handling of lazily-loaded i18n bundles](https://github.com/dojo/widget-core/issues/866)
  * [x] `dojo/widget-core` [Support registry factory for custom elements](https://github.com/dojo/widget-core/pull/903)
  * [x] `dojo/widgets` [Ensure Icon widget is themed](https://github.com/dojo/widgets/issues/522)
  * [x] `dojo/widgets` [Enum widget transpilation](https://github.com/dojo/widgets/issues/524)

# Release Candidate 1 (Mar 2018) ✅

* [x] More end developer tooling improvements
  * [x] `dojo/cli-build-app` Finish re-architecture of the build system
  * [x] `dojo/cli-build-widget` [Focused build process for Dojo 2 widgets as web components](https://github.com/dojo/cli-build-webpack/issues/257)
* [x] `dojo/stores` [Refactor Undo into more general History Collector](https://github.com/dojo/stores/pull/157)
* [x] `dojo/test-extras` [Refactor test-extras for subtree rending widget updates](https://github.com/dojo/test-extras/issues/101)
* [x] `dojo/widget-core` [Finish DOM abstraction](https://github.com/dojo/widget-core/issues/559)
* [x] `dojo/widget-core` [Subtree rendering](https://github.com/dojo/widget-core/issues/767)
* [x] `dojo/widget-core` [Custom elements refactor](https://github.com/dojo/widget-core/pull/864) and bug fixes
* [x] `dojo/widgets` [Icon widget](https://github.com/dojo/widgets/issues/463)
* [x] `dojo/widgets` [Standardize widget events](https://github.com/dojo/widgets/issues/302)

# Beta 5 (Jan 2018) ✅

* [x] `dojo/cli-build-app` Initial [re-architecture of the build system](https://github.com/dojo/cli-build-app)
* [x] `dojo/widget-core` [Improvements to using Custom Elements/Web Components](https://github.com/dojo/widget-core/issues/788)
* [x] `dojo/widget-core` More performance/memory improvements
* [x] `dojo/widgets` :sparkles: New Widgets :sparkles:
  * [x] [`Progress`](https://github.com/dojo/widgets/issues/385)
  * [x] [`Toolbar`](https://github.com/dojo/widgets/issues/386)
* [x] `dojo/examples` [Usage of new `dojo/stores` API](https://github.com/dojo/examples/issues/254) examples
* [x] `dojo/cli-create-theme` Improvements to [tooling around theme creation](https://github.com/dojo/cli-create-theme)
* [x] [Migrate to TypeScript 2.6](https://github.com/dojo/meta/issues/210)

# Beta 4 (Nov 2017) ✅

* [X] `dojo/widget-core` [Integrated virtual DOM](https://github.com/dojo/widget-core/pull/728)
* [X] `dojo/widget-core` Changes to classes
* [X] `dojo/widget-core` [Widget lifecycle changes](https://github.com/dojo/widget-core/pull/771)
* [X] `dojo/widget-core` [Deferred widget properties](https://github.com/dojo/widget-core/pull/736)
* [X] `dojo/widget-core` [Web Animations meta](https://github.com/dojo/widget-core/pull/713)
* [X] `dojo/widget-core` [Improvements to Custom Elements/Web Components](https://github.com/dojo/widget-core/pull/744)
* [X] `dojo/widget-core` Changes to allowed `ProjectorMixin` root return
* [X] `dojo/widget-core` [Performance/memory improvements](https://github.com/dojo/widget-core/pull/761)
* [X] `dojo/widgets` :sparkles: New Widgets :sparkles:
  * [X] [`AccordionPane`](https://github.com/dojo/widgets/issues/14)
  * [X] [`Tooltip`](https://github.com/dojo/widgets/issues/92)
  * [X] [`Listbox`](https://github.com/dojo/widgets/pull/312)
* [X] `dojo/widgets` Various standardization improvements
* [X] `dojo/stores` [New state container API](https://github.com/dojo/stores/pull/137)
* [X] `dojo/shim` [Changes to the way shims and polyfills are managed](https://github.com/dojo/shim/pull/114)
* [X] `dojo/routing` [Mulitple outlets](https://github.com/dojo/routing/pull/110)
* [X] Down-level emitting Iterators
* [X] Importing of `tslib`
* [X] [Migrate to Intern 4 for testing](https://github.com/dojo/meta/issues/192)

# Beta 3 (Oct 2017) ✅

* [X] `dojo/widgets` Refactor existing widgets to use `meta` DOM abstraction.
* [X] `dojo/widgets` Migrate tests to use `test/extras`
* [X] `dojo/widget-core` [Migrate from `WidgetRegistry` to `Registry`](https://github.com/dojo/widget-core/pull/667)
* [X] `dojo/widget-core` [Migrate away from global registry](https://github.com/dojo/widget-core/pull/668)
* [X] `dojo/widget-core` [Better invalidation strategy](https://github.com/dojo/widget-core/pull/692)
* [X] `dojo/widget-core` [Add `Matches` meta provider](https://github.com/dojo/widget-core/pull/638)
* [X] `dojo/widget-core` [Add `Drag` meta provider](https://github.com/dojo/widget-core/pull/637)
* [X] `dojo/widget-core` [Add `IntersectionOberserver` meta provider](https://github.com/dojo/widget-core/pull/696)

# Milestone 2017.09 ✅

* [X] `dojo/stores` Add [REST](https://github.com/dojo/stores/issues/124) API

# Milestone 2017.08 ✅

* [x] `dojo/dgrid`
	* [x] [DataProviders](https://github.com/dojo/dgrid/issues/4)
* [X] `dojo/widgets` Refactor existing widgets to use `meta`.
* [X] `dojo/widgets` Default theme
* [X] `dojo/widgets` Add additional widgets
	* [X] [Addons for TextInput](https://github.com/dojo/widgets/issues/91)

# Milestone Beta 2 ✅

* [x] `dojo/routing` [Container and Outlet support](https://github.com/dojo/routing/issues/88)
* [x] `dojo/widget-core`
	* [x] [Meta](https://github.com/dojo/widget-core/issues/507)
* [ ] `dojo/widgets` Default theme
* [x] `dojo/widgets` Additional widgets
	* [x] Button
	* [x] [Calendar](https://github.com/dojo/widgets/issues/1)
	* [x] CheckBox
	* [x] ComboBox
	* [x] Dialog
	* [x] Label
	* [x] Radio
	* [x] [Select](https://github.com/dojo/widgets/issues/59)
	* [x] SlidePane
	* [x] Slider
	* [x] [SplitPane](https://github.com/dojo/widgets/issues/110)
	* [x] [Switch](https://github.com/dojo/widgets/issues/110)
	* [x] [TabPane](https://github.com/dojo/widgets/issues/61)
	* [x] TextArea
	* [x] TextInput
	* [x] [TimePicker](https://github.com/dojo/widgets/issues/100)
	* [x] [TitlePane](https://github.com/dojo/widgets/pull/26)
	* [x] [Split out themes](https://github.com/dojo/widgets/issues/51)
	* [x] [Add icon via stackable themes](https://github.com/dojo/widgets/issues/54)
* [x] Upgrade to TypeScript 2.4

# Milestone 2017.07 ✅

* [x] `dojo/app` Review in context of recent widget-core refactor
* [x] `dojo/widget-core` and `dojo/widgets` A large number of small updates and refinements in preparation for Beta 2
* [x] Complete upgrade to TypeScript 2.4 (dynamic `import()` support, further use of weak types, string enums)

# Milestone 2017.06 ✅

* [x] `dojo/dgrid`
	* [x] [OnDemand Scrolling](https://github.com/dojo/dgrid/issues/39)
	* [x] Customizable [Cell Content](https://github.com/dojo/dgrid/issues/37) and [Headers/Footers](https://github.com/dojo/dgrid/issues/38)
* [x] `dojo/routing` [Container and Outlet support](https://github.com/dojo/routing/issues/88)
* [x] `dojo/widget-core` [Add dimensions and intersection observer support to `meta`](https://github.com/dojo/widget-core/issues/507)
* [x] `dojo/widget-core`] Significant API refinements to streamline and simply usage and consistency
* [x] `dojo/widgets` Add additional widgets
	* [x] [Calendar](https://github.com/dojo/widgets/issues/1)
	* [x] [TimePicker](https://github.com/dojo/widgets/issues/100)
	* [x] [TitlePane](https://github.com/dojo/widgets/pull/26)
* [x] Initial upgrade to TypeScript 2.4 (weak types)

# Milestone 2017.05 ✅

* [x] `dojo/widget-core`
	* [x] [jsx/tsx compatibility](https://github.com/dojo/widget-core/pull/475)
* [x] `dojo/widgets` Add additional widgets
	* [x] [SplitPane](https://github.com/dojo/widgets/issues/110)
	* [x] [Add icon via stackable themes](https://github.com/dojo/widgets/issues/54)
* [x] `dojo/web-editor` New [dojo/web-editor](https://github.com/dojo/web-editor/) package that extends Monaco editor for multi-file, TypeScript IntelliSense browser editor

# Milestone 2017.04 ✅

* [x] `dojo/dgrid` Alpha
	* [x] [HeaderCell](https://github.com/dojo/dgrid/pull/8)
	* [x] [Headers/Footers](https://github.com/dojo/dgrid/issues/11)
	* [x] [Row](https://github.com/dojo/dgrid/pull/7)
* [x] `dojo/test-extras` New [dojo/test-extras](https://github.com/dojo/test-extras/) package to simplify testing with Dojo 2 widgets and Intern
* [x] `dojo/widget-core` [State containers](https://github.com/dojo/widget-core/issues/440)
* [x] `dojo/widgets` Add additional widgets
	* [x] [Select](https://github.com/dojo/widgets/issues/59)
	* [x] [Switch](https://github.com/dojo/widgets/issues/110)
	* [x] [TabPane](https://github.com/dojo/widgets/issues/61)
	* [x] [Split out themes](https://github.com/dojo/widgets/issues/51)

# Milestone 2017.03 ✅

* [x] `dojo/widgets` (subset of final widget set)
	* [x] Button
	* [x] CheckBox
	* [x] ComboBox
	* [x] Dialog
	* [x] Label
	* [x] Radio
	* [x] SlidePane
	* [x] Slider
	* [x] TextArea
	* [x] TextInput

# Milestone Beta 1 ✅

The following packages will be considered beta at the time of the Beta 1 release:

* [x] `dojo/cli`
    * [x] `dojo/cli-build`
    * [x] `dojo/cli-create-app`
    * [x] `dojo/cli-test-intern`
* [x] `dojo/compose`
* [x] `dojo/core`
* [x] `dojo/has`
* [x] `dojo/i18n`
* [x] `dojo/interfaces`
* [x] `dojo/loader`
* [x] `dojo/routing`
* [x] `dojo/shim`
* [x] `dojo/widget-core`

# Milestone 2017.02 ✅

* [x] `dojo/cli` [eject command](https://github.com/dojo/cli/issues/44)
* [x] `dojo/cli-build` [upgrade from webpack 1 to 2](https://github.com/dojo/cli-build/pull/67)
* [x] `dojo/core` [update request API to match fetch](https://github.com/dojo/core/issues/253)
* [x] `dojo/compose` Refinements for TypeScript 2.2 Classes
* [x] `dojo/dgrid` Alpha feature development
	* [x] [Cell](https://github.com/dojo/dgrid/pull/6)
* [x] `dojo/examples` Update [ToDoMVC](https://github.com/dojo/examples/pull/185) and [ToDoMVC-kitchensink](https://github.com/dojo/examples/pull/190) example implementations to leverage TS 2.2 Classes and widget-core refactor
* [x] `dojo/i18n` Multiple stability and performance improvements for i18n and cldr-data
* [x] `dojo/widget-core` Widget CSS beta
* [x] `dojo/widget-core` Numerous issues to stabilize and refine API, leverage decorators, improve theming and virtual DOM handling
* [x] `dojo/widgets` Add new widgets
	* [x] [Dialog](https://github.com/dojo/widgets/issues/3)
	* [x] [SlidePane](https://github.com/dojo/widgets/issues/2)
* [x] `grunt-dojo2` [Add TypeDoc task for API documentation generation](https://github.com/dojo/grunt-dojo2/pull/103)
* [x] Major refactor across packages to leverage TypeScript 2.2 classes
	* [x] [dojo/routing](https://github.com/dojo/routing/issues/69)
	* [x] [dojo/stores](https://github.com/dojo/stores/pull/109)
	* [x] [dojo/widget-core](https://github.com/dojo/widget-core/pull/326)
	* [x] [dojo/widgets](https://github.com/dojo/widgets/pull/28)

# Milestone 2017.01 ✅

* [x] `dojo/cli` [`test` command](https://github.com/dojo/cli-test-intern/pull/1)
* [x] `dgrid 2` POC refinements
* [x] `dojo/stores` Alpha, and decide on next steps towards beta
* [x] `dojo/stores` Addition of [IndexedDB stores](https://github.com/dojo/stores/issues/45), and [data transformation APIs](https://github.com/dojo/stores/issues/7)
* [x] `dojo/widget-core` Widget CSS alpha
* [x] `dojo/widget-core` Refine approach to widgets and properties
* [x] [Switch to using @scoped packages](https://github.com/dojo/meta/issues/129) (feasible with dropping bower support
* [x] Finish remaining [TypeScript 2.1 updates](https://github.com/dojo/meta/issues/111) ([async/await refactor of APIs](https://github.com/dojo/meta/issues/70), support additional/partial types)

# Milestone 2016.12 ✅

* [x] `dojo/cli` Bug fixes
* [x] `dojo/shim` Migrate from RxJS Observables to [ES8+ Observables shim](https://github.com/dojo/shim/issues/59)
* [x] `dojo/stores` [Materialize API](https://github.com/dojo/stores/pull/73)
* [x] `dgrid 2` POC
* [x] `dojo/widgets` Continue widget API refinements ([split `d` into `v` and `w`](https://github.com/dojo/widgets/issues/162), [implement factory registry](https://github.com/dojo/widgets/issues/165), [improved widget binding](https://github.com/dojo/widgets/issues/168) )
* [x] `dojo/widgets` [i18n alpha](https://github.com/dojo/widgets/commit/dbcaf7b0ccdb092d55da087ba51c07a30bea8499)
* [x] API documentation generation POC
* [x] [Upgrade packages and type strictness to support TypeScript 2.1](https://github.com/dojo/meta/issues/124)
* [x] Start TypeScript 2.1 updates (async/await refactor of APIs, support additional/partial types)

# Milestone 2016.11 ✅

* [x] `dojo/cli` Further delivery of build tooling (`cli version`)
* [x] `dojo/examples` Further development of Monster Cards Example application
* [x] `dojo/i18n` Additional i18n functionality (localisation of dates, times, numbers, etc.)
* [x] `dojo/shim` Add ES8 features (`padLeft/padRight`, `global`, `Object.values/Object.entries`)
* [x] `dojo/streams` Split streams from `dojo/core` into new package
* [x] `dojo/widgets` Major refactor of `dojo/widgets` to implement widget base classes, refine APIs, improve state, etc.
* [x] a11y POC
* [x] Significant cleanup to use @types and typings

# Milestone 2016.10 ✅

* [x] `dojo/app` Integration of `dojo-app` with `dojo-routing`
* [x] `dojo/app` More feature rich declarative application markup
* [x] `dojo/cli` Delivery of key CLI features
* [x] `dojo/cli` Initial delivery of user-facing build command
* [x] `dojo/core` Basic debugging instrumentation in `dojo-compose` and `dojo-core`
* [x] `dojo/core` Add core concept of an `IdentityRegistry`
* [x] `dojo/examples` Significant development on Monster Cards Example application
* [x] `dojo/interfaces` Common interfaces split into new package
* [x] `dojo/i18n` i18n for text resources
* [x] `dojo/stores` Initial delivery of `dojo-stores` and a memory store
* [x] `dojo/widgets` Initial base theme for widgets
* [x] `dojo/widgets` Initial delivery of animations for widgets
* [x] `dojo/widgets` Definition and implementation of base classes
* [x] `dojo/widgets` Definition of widget base classes
* [x] CSS Modules for structural CSS
* [x] Migrate to native Promises when available
* [x] Complete migration to TypeScript 2.0, including strict null checks, no implicit `this` and usage of `readonly`

# Milestone 2016.09 ✅

* [x] `dojo/cli` Updates to tooling and packaging making it easier to ship packages
* [x] `dojo/compose` Improvements to class system
* [x] `dojo/examples` Initial development on Example Monster Cards App
* [x] `dojo/widgets` Improve extensibility of widgets by downstream users
* [x] Repackage to make packages more usable