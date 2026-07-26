# Katsumi Maki

このGitHubでは、主に以下のような検証環境やサンプルを公開しています。

* Containerlabを使ったネットワーク検証環境
* Arista、Juniper、SONiCを使ったマルチベンダー構成
* BGP、OSPF、EVPN、VXLANなどのネットワーク技術
* gNMI、Prometheus、Loki、Grafanaを使った監視・可視化
* Robot Framework、Nornir、pyATSを使ったネットワーク自動化
* MCPや生成AIを活用したネットワーク調査・運用の検証

## 主なリポジトリ

### [Multivendor Network Observability Lab](https://github.com/katsumi2018/clab-multivendor-observability)

マルチベンダーネットワークからテレメトリやログを収集し、Grafanaで可視化する検証環境です。MCPを利用した自然言語による障害調査も試しています。

### [MCP for Multivendor EVPN/VXLAN IP-CLOS](https://github.com/katsumi2018/clab-mcp-ipclos)

EVPN/VXLANのネットワーク環境にMCP Serverを組み合わせ、自然言語からネットワーク機器の確認や調査を行う検証環境です。

### [Multivendor EVPN/VXLAN CLOS Lab](https://github.com/katsumi2018/clab-multivendor-evpn-vxlan-clos)

複数ベンダーのネットワークOSを使って、EVPN/VXLANによるCLOSネットワークを構築する検証環境です。

### [Robot Framework OSPF Lab](https://github.com/katsumi2018/clab-robotframework-ceos-ospf)

Robot Frameworkを使って、OSPFネットワークの状態確認や試験を自動化する検証環境です。

### [gRPC Dial-Out Telemetry Collector](https://github.com/katsumi2018/grpc-dialout-collector-compose)

JuniperのStreaming Telemetryを収集し、PrometheusとGrafanaで可視化する環境です。

## Links

* [Qiita](https://qiita.com/k-maki)

