# Container images

## Building container images:

* CSM Jenkins currently uses docker; although, verifying interoperability with podman and buildah is recommended. The defacto
  standard GitHub Action for building and pushing images is [docker/build-push-action](https://github.com/docker/build-push-action),
  which uses [Buildx](https://github.com/docker/buildx).

* [Use multi-stage builds](https://docs.docker.com/develop/develop-images/multistage-build/) as appropriate

* Sign container images using [cosign](https://github.com/sigstore/cosign) with the
  [CSM build key](https://github.com/Cray-HPE/csm/tree/main/security/sign/keys#build-keys) corresponding to the CI pipeline used:

  * For CSM Jenkins, the csm-shared-library function [`publishCsmDockerImage` automatically signs
    images](https://github.com/Cray-HPE/csm-shared-library/blob/main/vars/publishCsmDockerImage.groovy#L59)
    after pushing them to the registry.

  * For GitHub Actions, see the [Cray-HPE/nexus3 build.yaml 
    workflow](https://github.com/Cray-HPE/csm-shared-library/blob/main/vars/publishCsmDockerImage.groovy#L59)
    as an example. The `COSIGN_KEY` Cray-HPE organization secret is available and intended to be passed as the argument to the
    `-key` option. Note that access to the GCP KMS requires authentication using the service account key in the `COSIGN_GCP_SA_KEY`
    secret. For example:

    ```
    name: Build image

    on:
      push:
        branches:
          - '**'
        tags:
          - 'v*.*.*'
      pull_request:
        branches:
          - main
      workflow_dispatch:

    env:
      registry: artifactory.algol60.net/csm-docker
      #image_name: your-image-name

    jobs:
      build:
        runs-on: ubuntu-latest

        permissions:
          contents: 'read'
          id-token: 'write'

        steps:
          - name: Checkout
            uses: actions/checkout@v2

          - name: Docker meta
            id: meta
            uses: docker/metadata-action@v3
            with:
              images: ${{ env.registry }}/${{ startsWith(github.ref, 'refs/tags/v') && 'stable' || 'unstable' }}/${{ env.image_name }}
              labels: |
                org.opencontainers.image.vendor=Hewlett Packard Enterprise Development LP
              tags: |
                type=schedule
                type=ref,event=branch
                type=ref,event=pr
                type=semver,pattern={{version}}
                type=semver,pattern={{major}}.{{minor}}
                type=semver,pattern={{major}},enable=${{ !startsWith(github.ref, 'refs/tags/v0.') }}
                type=sha,format=short,prefix=

          - name: Set up QEMU
            uses: docker/setup-qemu-action@v1

          - name: Set up Docker Buildx
            uses: docker/setup-buildx-action@v1

          - name: Install cosign
            uses: sigstore/cosign-installer@main

          - name: Check cosign install
            run: cosign version

          - id: 'auth'
            name: 'Authenticate to Google Cloud'
            uses: 'google-github-actions/auth@v0'
            with:
              workload_identity_provider: 'projects/672506737953/locations/global/workloadIdentityPools/github-cray-hpe/providers/github'
              service_account: 'cosign@sdlc-ops.iam.gserviceaccount.com'

          - name: Set up Google Cloud SDK
            uses: google-github-actions/setup-gcloud@v0

          - name: Use gcloud CLI
            run: gcloud info

          - name: Login to Artifactory Registry
            uses: docker/login-action@v1
            with:
              registry: ${{ env.registry }}
              username: ${{ secrets.ARTIFACTORY_ALGOL60_USERNAME }}
              password: ${{ secrets.ARTIFACTORY_ALGOL60_TOKEN }}

          - name: Build and push
            uses: docker/build-push-action@v2
            with:
              context: .
              push: ${{ github.event_name != 'pull_request' }}
              tags: ${{ steps.meta.outputs.tags }}
              labels: ${{ steps.meta.outputs.labels }}

          - name: Sign image tags
            if: ${{ github.event_name != 'pull_request' }}
            env:
              COSIGN_KEY: ${{ secrets.COSIGN_KEY }}
              IMAGES: ${{ steps.meta.outputs.tags }}
            run: sort -t ':' -k '1,1' -u <<< "$IMAGES" | xargs -t -n 1 cosign sign --key "$COSIGN_KEY"
      ```

# Helm charts

* Follow [Helm's best practices](https://helm.sh/docs/chart_best_practices/); only deviate for _good_ reasons.

* Target Helm 3 and format Chart.yaml based on the [canonical example](https://helm.sh/docs/topics/charts/#the-chartyaml-file), 
  see also [chart_formatter.py].

  * Use `apiVersion: v2` in Chart.yaml

  * Helm enforces the `version` field according to [SemVer2](https://semver.org/). Reserve patch number increments for bug fixes.
    Any enhancement s, however trivial or minor, should at least increment the minor number with a `0` patch number.

  * Dependencies go under the `dependencies` field in Chart.yaml; requirements.yaml is deprecated.

    * Use repository URLs, not aliases. The CSM chart repository is at `https://artifactory.algol60.net/artifactory/csm-helm-charts/`.

  * Use [artifacthub.io annoations](https://artifacthub.io/docs/topics/annotations/helm/), specifically `artifacthub.io/license`
    and `artifacthub.io/images` to list the chart's dependent images.

* Kubernetes resources should include recommended defaults. Consult https://snyk.io/security-rules/kubernetes/.

* Reference image repositories from _official_ upstream registries (e.g., `docker.io/libary/alpine:latest`) as opposed to HPE registry
  mirrors (e.g., `artifactory.algol60.net/docker.io/library/alpine:latest`).

  * Use [CSM built third-party images](https://github.com/Cray-HPE/container-images) as necessary to resolve vulnerabilities, not to
    avoid upgrades.

  * Use _stable_ CSM images (i.e., with repository prefix `artifactory.algol60.net/csm-docker/stable`) by default,
    and **never** use _unstable_ images in a released chart version.

* Specify image settings in values.yaml following this convention:

  ```
  <name>:
    image:
      repository: docker.io/library/alpine
      tag: latest
      pullPolicy: IfNotPresent
  ```

  where a template contains the following attributes in a container spec:

  ```
  image: {{ .Values.<name>.image.repository }}:{{ .Values.<name>.image.tag }}
  imagePullPolicy: {{ .Values.<name>.image.pullPolicy }}
  ```

  * When an image tag is intended to track the chart's `appVersion` attribute (in Chart.yaml), do not specify a default `image.tag` setting
    in values.yaml; instead, have the tag default to `.Chart.AppVersion` in the container spec:

    ```
    image: {{ .Values.<name>.image.repository }}:{{ default .Chart.AppVersion .Values.<name>.image.tag }}
    ```

    Also include a comment in values.yaml explaining the tag tracks the `appVersion`:

    ```
    <name>:
      image:
        repository: artifactory.algol60.net/csm-docker/stable/my-app
        # tag defaults to chart appVersion
    ```

    > Note that single-application charts may omit the `<name>` key; although, this can cause confusion if a future version needs
    > additional container images and is not generally recommended.


# Loftsman manifests

# RPMs

# Code scanning

## Vulnerabilities

Snyk, trivy, grype

## Static analysis

SonarQube/SonarCloud, CodeQL