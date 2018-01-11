## Example `pmake.yml`
This is the `pmake` specification file that is used for the [Short.ly URL Shortener](https://github.com/emm035/short.ly). It specifies a 2-step build that involves compiling the frontend and backend (step 1) followed by dockerizing the results (step 2).
```yaml
groups:
- - tag: frontend
    directive: frontend
  - tag: backend
    directive: backend
- - tag: dockerize
    directive: dockerize
directives:
  backend:
    require:
      build_tool:
        opt:
        - mvn
        err: Maven is not installed
    run:
    - cmd: "{build_tool} package"
      msg: Packaging Java files
    path: backend
    log_file: log/build/backend.log
  dockerize:
    require:
      docker_compose:
        opt:
        - docker-compose
        err: docker-compose is not installed
      docker:
        opt:
        - docker
        err: docker is not installed
    run:
    - cmd: "{docker_compose} down"
      msg: Removing existing containers
    - cmd: "{docker_compose} build"
      msg: Building new images
    - cmd: "{docker_compose} up --no-start"
      msg: Creating containers with new images
    log_file: log/build/dockerize.log
  frontend:
    require:
      build_tool:
        opt:
        - yarn
        - npm
        err: Neither Yarn nor NPM is installed
    run:
    - cmd: "{build_tool} build"
      msg: Compiling static JS files
    path: frontend
    log_file: log/build/frontend.log
```
## Example `pmake.json`
This is the JSON version of the above YAML file
```json
{
  "groups": [
    [
      {
        "tag": "frontend",
        "directive": "frontend"
      },
      {
        "tag": "backend",
        "directive": "backend"
      }
    ],
    [
      {
        "tag": "dockerize",
        "directive": "dockerize"
      }
    ]
  ],
  "directives": {
    "backend": {
      "require": {
        "build_tool": {
          "opt": [ "mvn" ],
          "err": "Maven is not installed"
        }
      },
      "run": [
        {
          "cmd": "{build_tool} package",
          "msg": "Packaging Java files"
        }
      ],
      "path": "backend",
      "log_file": "log/build/backend.log"
    },
    "dockerize": {
      "require": {
        "docker_compose": {
          "opt": [ "docker-compose" ],
          "err": "docker-compose is not installed"
        },
        "docker": {
          "opt": [ "docker" ],
          "err": "docker is not installed"
        }
      },
      "run": [
        {
          "cmd": "{docker_compose} down",
          "msg": "Removing existing containers"
        },
        {
          "cmd": "{docker_compose} build",
          "msg": "Building new images"
        },
        {
          "cmd": "{docker_compose} up --no-start",
          "msg": "Creating containers with new images"
        }
      ],
      "log_file": "log/build/dockerize.log"
    },
    "frontend": {
      "require": {
        "build_tool": {
          "opt": [ "yarn", "npm" ],
          "err": "Neither Yarn nor NPM is installed"
        }
      },
      "run": [
        {
          "cmd": "{build_tool} build",
          "msg": "Compiling static JS files"
        }
      ],
      "path": "frontend",
      "log_file": "log/build/frontend.log"
    }
  }
}
```