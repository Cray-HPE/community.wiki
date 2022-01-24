# Container images

# Helm charts

* Follow [Helm's best practices](https://helm.sh/docs/chart_best_practices/); only deviate for _good_ reasons.

* Target Helm 3 and format Chart.yaml based on the [canonical example](https://helm.sh/docs/topics/charts/#the-chartyaml-file), 
  see also [chart_formatter.py].

  * Use `apiVersion: v2` in Chart.yaml

  * Helm enforces the `version` field according to [SemVer2](https://semver.org/). Reserve patch number increments for bug fixes.
    Any enhancements, however trivial or minor, should at least increment the minor number with a `0` patch number.

  * Dependencies go under the `dependencies` field in Chart.yaml; requirements.yaml is deprecated.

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