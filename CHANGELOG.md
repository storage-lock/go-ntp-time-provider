# Changelog

## v0.1.2
_发布日期：2027-01-01_

- ci: workflow 改用 `go-version-file` 读取 go.mod 的 Go 版本，不再写死 1.23/1.25

## v0.0.6
_发布日期：2026-10-24_

- ci: test NTP provider with Go 1.23

## v0.0.5
_发布日期：2026-10-24_

- build: adopt published go-events v0.0.5

## v0.0.4
_发布日期：2026-10-12_

- test: NTP 测试不再要求默认列表里每一台服务器都可达

## v0.0.3
_发布日期：2026-10-12_

- build: 依赖改为已发布的 go-storage v0.0.3，移除本地 replace
- 更新 go-ntp-time-provider

## v0.0.2
_发布日期：2023-08-07_

- upgrade storage from v0.0.1 to v0.0.2

## v0.0.1
_发布日期：2023-08-07_

- go mod tidy

## v0.1.1
_发布日期：2026-12-30_

- build: 依赖对齐到 go-storage v0.2.0
