## Overview
This section delivers a minimal gRPC backend service, a Flutter client integration, and deployment on Raspberry Pi.
The goal is to understand Protobuf contracts, RPC communication, and cross-platform testing.

Deliverable: gRPC service + Flutter client integration + wiki entry

## Protobuf Definition
gauge_service.proto defines the shared contract:
```
syntax = "proto3";

package gauge;

service GaugeService {
  rpc GetGauge (GaugeRequest) returns (GaugeResponse);
}

message GaugeRequest { int32 id = 1; }
message GaugeResponse {
  int32 id = 1;
  string name = 2;
  double value = 3;
}
```

## Node.js gRPC Server
src/server.ts:
```
const getGauge = (call, callback) => {
  callback(null, {
    id: call.request.id,
    name: "Temperature Sensor",
    value: 42.7,
  });
};

server.addService(GaugeService.service, { GetGauge: getGauge });
server.bindAsync("0.0.0.0:50051", grpc.ServerCredentials.createInsecure(), () => {
  server.start();
});
```

And we run: ```npm start```

## Local Test Client
src/client.ts:
```
client.GetGauge({ id: 1 }, (err, res) => console.log(res));
```

we run: ```npx ts-node src/client.ts```

Expected output: ```{ id: 1, name: 'Temperature Sensor', value: 42.7 }```

## Flutter Integration
Generate Dart code:
```
protoc --dart_out=grpc:lib/protos lib/protos/gauge_service.proto
```

Simple API wrapper:
```
class GaugeApi {
  final client = GaugeServiceClient(
    ClientChannel('127.0.0.1',
      port: 50051,
      options: const ChannelOptions(credentials: ChannelCredentials.insecure()),
    ),
  );

  Future<GaugeResponse> getGauge(int id) =>
      client.getGauge(GaugeRequest()..id = id);
}
```

Test UI calls:
Gauge 1: Temperature Sensor (value: 42.70)

