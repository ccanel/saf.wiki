SAF can optionally use [gRPC](http://www.grpc.io) for inter-machine
communication (ZeroMQ is the other option).

gRPC's C++ installation instructions for building from source are
[here](https://github.com/grpc/grpc/tree/master/examples/cpp).  Some
systems, such as Debian, provide packages, but keep in mind that you
need both the C and C++ libraries (e.g., `libgrpc-dev` and `libgrpc++-dev`).

*Note*: gRPC requires Protobuf support, but compiling gRPC when more
than one version of `libprotobuf` is installed doesn't work out of the box.
For example, the packaged version of `libprotobuf` that ships with Ubuntu might
conflict with what you have installed manually in `/usr/local`.  See
[this issue](https://github.com/grpc/grpc/issues/9549) for a workaround.