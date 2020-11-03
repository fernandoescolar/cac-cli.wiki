Install latest version using `dotnet` client:

> dotnet tool install --global cac-cli --version 0.0.1-beta1

Create a new file called `file.yml` with the content bellow:

```yaml
parameters:
  environment:

packages:
- name: cac.sample
  version: 0.0.1-beta1

providers:
- sample: sample
  var1: ${{parameters.environment}}1
  var2: ${{parameters.environment}}2
  var3: ${{parameters.environment}}3

variables:
  list:
  - name: ${{ providers.sample.var1 }}
  - name: ${{ providers.sample.var2 }}
  - name: ${{ providers.sample.var3 }}

activities:
- for_each: ${{ variables.list }}
  as: item
  activities:
  - sample: ${{ item.name }}
```

Execute `plan` CAC:

> cac plan file.yml -p environment=dev

You should find the output bellow in your terminal:

```bash
packages
  Downloading: cac.sample v0.0.1-beta1
plan
  Name to write: dev1
  Name to write: dev2
  Name to write: dev3
```