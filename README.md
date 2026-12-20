# terraform-docker-artifact-packager

Terraform module to build an artifact, such as a Lambda zip, in a Docker image
and copy it to the machine running Terraform.

## Features

- Builds in Docker, so the host needs no language toolchains
- Copies a zip file or a whole directory out of any build stage
- Rebuilds when the build context or build args change, or on demand
- Each build gets a new file name, so resources that use it see the change

## Usage

```hcl
module "artifact_packager" {
  source = "github.com/cruxstack/terraform-docker-artifact-packager?ref=v1.x.x"

  docker_build_context = "${path.module}/app"
  docker_build_target  = "package"
  artifact_src_path    = "/tmp/package.zip"
}
```

The machine running Terraform needs Docker, and the `kreuzwerker/docker`
provider configured for its daemon. The build context must hold a `Dockerfile`.

Pass the `artifact_package_path` output to whatever uses the artifact, such as a
Lambda function's `filename`. See [`examples/complete`](examples/complete) for a
Node.js Lambda function.

## Inputs

This module also accepts the [`cloudposse/label/null`](https://registry.terraform.io/modules/cloudposse/label/null/latest) context inputs, such as `name`, `tags` and `context`.

| Name | Description | Type | Default | Required |
| --- | --- | --- | --- | --- |
| `docker_build_context` | The context to use when building the Docker image. | `string` | n/a | yes |
| `docker_build_target` | The target to use when building the Docker image. | `string` | n/a | yes |
| `artifact_src_path` | The path in the Docker container from which to copy the artifact. | `string` | n/a | yes |
| `artifact_src_type` | The type of artifact to copy. Accepts 'zip' or 'directory'. | `string` | `"zip"` | no |
| `docker_build_args` | Additional arguments to pass to Docker during the build process. | `map(string)` | `{}` | no |
| `artifact_dst_directory` | The destination directory on the host machine to which the artifact will be copied. | `string` | `""` | no |
| `force_rebuild_id` | A unique identifier that, when changed, will force the Docker image to be rebuilt. | `string` | `""` | no |
| `os_compatibility` | The operating system of the Terraform environment. Accepts 'unix' or 'windows'. | `string` | `"unix"` | no |

See the [registry](https://registry.terraform.io/modules/cruxstack/artifact-packager/docker/latest?tab=inputs)
for every input.

## Outputs

| Name | Description |
| --- | --- |
| `artifact_package_path` | The local path where the artifact is located. |

## License

Apache-2.0. See [LICENSE](LICENSE).
