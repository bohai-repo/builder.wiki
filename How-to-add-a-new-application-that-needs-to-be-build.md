## Clone code

```
git clone -b develop https://github.com/bohai-repo/builder.git
```

## Create app directory

app: flask-demo

```
cd builder
mkdir flask-demo && cd flask-demo
```

## Add Code

Python Example: main.py

```
from flask import Flask

app = Flask(__name__)


@app.route('/', methods=['GET'])
def main():
    return "Hello World"


if __name__ == '__main__':
    app.run()
```

## Add Dockerfile

```
FROM python:3.7-alpine
WORKDIR /
RUN pip3 install Flask
ADD main.py /
CMD ["python3", "main.py"]
```

Okay, let's introduce it in the compilation script build.sh

## Add build.sh

file path: builder/build.sh

```
function flask-demo() {
    cd ./flask-demo
    docker build . -t ${build_report}/${alias_app}:${build_version}
}
```


Add this application in workflow to trigger automatic build when submitting code information that includes flask-demo 

file path: builder/.github/workflows/builder.yml

```
  build-flask-demo-amd64:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Launch Builder
        if: ${{ contains(github.event.head_commit.message, 'flask-demo') }}
        run: |
          docker login --username=${{ secrets.ALIYUN_USERNAME }} --password=${{ secrets.ALIYUN_PASSWORD }} registry.cn-hangzhou.aliyuncs.com
          /bin/bash build.sh flask-demo flask-demo 1.0.0-SNAPSHOT
```

Try submitting the code to see if it has been built！

