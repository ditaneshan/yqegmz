# 分布式链路追踪 Jaeger 的应用实践

在微服务架构下，一次用户请求通常会穿越网关、鉴权、订单、库存、支付等多个服务。若缺少统一的可观测能力，定位延迟抖动、错误传播和上下游依赖问题会非常困难。Jaeger 的价值在于把请求在各服务中的调用路径、耗时和标签统一呈现，让链路可见、问题可定位、优化可验证。对于团队而言，这不仅是监控工具，更是 [架构设计](https://main-ayx-app.com.cn) 落地后的重要反馈闭环。

Jaeger 的典型链路由 Trace、Span 和 Context 三部分组成。Trace 表示一次完整请求，Span 表示其中一个操作，Context 则负责跨进程传递追踪信息。实践中，建议在入口层统一注入 Trace ID，在核心业务与外部依赖调用处打点，并在错误、超时、重试等关键节点补充标签。这样做的好处是，既能看清全局路径，也能在局部快速定位瓶颈。

下面以 Go 和 OpenTelemetry 为例，演示如何把链路上报到 Jaeger：

```go
package main

import (
	"context"
	"log"
	"time"

	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/exporters/jaeger"
	"go.opentelemetry.io/otel/sdk/resource"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	semconv "go.opentelemetry.io/otel/semconv/v1.21.0"
)

func initTracer() func() {
	exp, err := jaeger.New(jaeger.WithCollectorEndpoint())
	if err != nil {
		log.Fatal(err)
	}

	tp := sdktrace.NewTracerProvider(
		sdktrace.WithBatcher(exp),
		sdktrace.WithResource(resource.NewWithAttributes(
			semconv.SchemaURL,
			semconv.ServiceName("order-service"),
		)),
	)
	otel.SetTracerProvider(tp)
	return func() { _ = tp.Shutdown(context.Background()) }
}

func main() {
	shutdown := initTracer()
	defer shutdown()

	tracer := otel.Tracer("order-service")
	ctx, span := tracer.Start(context.Background(), "CreateOrder")
	defer span.End()

	time.Sleep(20 * time.Millisecond) // 模拟下游调用
	_ = ctx
}
```

真正落地时，重点不在“是否接入”，而在“是否接得合理”。首先，采样策略要结合流量规模设计：高并发场景下可采用概率采样或基于错误的条件采样，避免全量上报带来的存储压力。其次，Span 命名应保持稳定、语义明确，便于检索与聚合。再次，标签设计应围绕业务指标，例如订单 ID、接口类型、错误码、依赖方名称，但要避免写入高基数字段，否则会放大存储与查询成本。围绕 [性能优化](https://go-ayx-app.com.cn) 做治理时，Jaeger 的价值在于让“慢在哪里”变得可量化，而不是停留在经验判断。

在排障场景中，Jaeger 尤其适合定位跨服务问题。比如某次下单接口 P99 延迟升高，通过 Trace 视图可以发现真正耗时集中在库存服务的远程调用，而不是网关或订单主流程；进一步查看 Span 标签，可确认是连接池耗尽还是重试风暴导致。对于复杂业务流，建议把幂等校验、消息投递、异步回调也纳入追踪体系，这样能覆盖更多 [分布式处理](https://home-ayx-app.com.cn) 场景，减少“异步黑盒”带来的排查盲区。

从工程视角看，Jaeger 最重要的不是“画图”，而是把链路数据转化为可执行的优化动作：缩短关键路径、降低不必要的远程调用、压缩重试次数、识别热点依赖。只要采样、标签、命名和告警规则设计得当，链路追踪就能从事后分析工具，升级为持续改进体系的一部分。

## 扩展阅读与技术资源

- [https://index-ayx-app.com.cn](https://index-ayx-app.com.cn)
- [https://about-ayx-app.com.cn](https://about-ayx-app.com.cn)

你这条消息里我目前只看到了 2 个资源域名；如果你把剩余 5 个补充给我，我可以继续把“扩展阅读与技术资源”补全成 7 个。
