首先启用 flake 功能，若已启用 flake . 请直接参考接下来的 flake.nix 文件

## 1. 启用 Flake 

在您的 NixOS 配置文件中加入以下内容

```diff
  { config, pkgs, ... }:

  {
    imports = [
        xxx.nix 
    ];

    # 省略一些配置...
  
++  nix.settings.experimental-features = [ "nix-command" "flakes" ];

    #...
  }
```

## 2. 使用 flake 参与开发

对 ```nix develop``` 命令使用以下 flake 文件即可进入开发环境

```nix
{
  description = "R3PLAYX Developement Environment";
  inputs.nixpkgs.url = "github:NixOS/nixpkgs/master";
  inputs.flake-utils.url = "github:numtide/flake-utils";

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system: let
      pkgs = nixpkgs.legacyPackages.${system};
    in {
      devShell = pkgs.mkShell {
        nativeBuildInputs = [ pkgs.bashInteractive ];
        buildInputs = with pkgs; [
          nodePackages.prisma
          nodePackages.yarn
          nodejs_18
	 corepack_18
        ];
        shellHook = with pkgs; ''
          export PRISMA_MIGRATION_ENGINE_BINARY="${prisma-engines}/bin/schema-engine"
          export PRISMA_QUERY_ENGINE_BINARY="${prisma-engines}/bin/query-engine"
          export PRISMA_QUERY_ENGINE_LIBRARY="${prisma-engines}/lib/libquery_engine.node"
          export PRISMA_INTROSPECTION_ENGINE_BINARY="${prisma-engines}/bin/introspection-engine"
          export PRISMA_FMT_BINARY="${prisma-engines}/bin/prisma-fmt"
        '';
      };
    });
}
```