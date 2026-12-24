# Openstead Edge Runtime

The `openstead` branch builds Openstead's Deno-based Edge Functions engine from this fork. The platform pins a full source commit and validates OCI source/revision labels before starting it. Function authorization happens in the platform gateway. Native isolated user workers enforce memory and execution limits.

```sh
revision=$(git rev-parse HEAD)
docker build --target edge-runtime-base --build-arg VCS_REF="$revision" --build-arg GIT_V_TAG="openstead-$revision" -t "ghcr.io/opensteadhq/edge-runtime:sha-$revision" .
```

This target includes the native JavaScript/TypeScript/WASM runtime without the optional ONNX shared library. Native crypto and protocol compatibility are retained. The Openstead workflow publishes commit-addressed images; publishing does not deploy production services.
