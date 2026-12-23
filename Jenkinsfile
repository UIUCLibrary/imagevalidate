import org.jenkinsci.plugins.pipeline.modeldefinition.Utils
library identifier: 'JenkinsPythonHelperLibrary@2024.2.0', retriever: modernSCM(
  [$class: 'GitSCMSource',
   remote: 'https://github.com/UIUCLibrary/JenkinsPythonHelperLibrary.git',
   ])


def SHARED_PIP_CACHE_VOLUME_NAME = 'pipcache'
def installMSVCRuntime(cacheLocation){
    def cachedFile = "${cacheLocation}\\vc_redist.x64.exe".replaceAll(/\\\\+/, '\\\\')
    withEnv(
        [
            "CACHED_FILE=${cachedFile}",
            "RUNTIME_DOWNLOAD_URL=https://aka.ms/vs/17/release/vc_redist.x64.exe"
        ]
    ){
        lock("${cachedFile}-${env.NODE_NAME}"){
            powershell(
                label: 'Ensuring vc_redist runtime installer is available',
                script: '''if ([System.IO.File]::Exists("$Env:CACHED_FILE"))
                           {
                                Write-Host 'Found installer'
                           } else {
                                Write-Host 'No installer found'
                                Write-Host 'Downloading runtime'
                                [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12;Invoke-WebRequest "$Env:RUNTIME_DOWNLOAD_URL" -OutFile "$Env:CACHED_FILE"
                           }
                        '''
            )
        }
        powershell(label: 'Install VC Runtime', script: 'Start-Process -filepath "$Env:CACHED_FILE" -ArgumentList "/install", "/passive", "/norestart" -Passthru | Wait-Process;')
    }
}

def getPypiConfig() {
    node(){
        configFileProvider([configFile(fileId: 'pypi_config', variable: 'CONFIG_FILE')]) {
            def config = readJSON( file: CONFIG_FILE)
            return config['deployment']['indexes']
        }
    }
}


def createWindowUVConfig(){
    def scriptFile = 'ci\\scripts\\new-uv-global-config.ps1'
    if(! fileExists(scriptFile)){
        checkout scm
    }
    return powershell(
        label: 'Setting up uv.toml config file',
        script: "& ${scriptFile} \$env:UV_INDEX_URL \$env:UV_EXTRA_INDEX_URL",
        returnStdout: true
    ).trim()
}

def createUnixUvConfig(){

    def scriptFile = 'ci/scripts/create_uv_config.sh'
    if(! fileExists(scriptFile)){
        checkout scm
    }
    return sh(label: 'Setting up uv.toml config file', script: "sh ${scriptFile} " + '$UV_INDEX_URL $UV_EXTRA_INDEX_URL', returnStdout: true).trim()
}

def mac_wheels(pythonVersions, testPackages, params, wheelStashes){
    def selectedArches = []
    def allValidArches = ['arm64', 'x86_64']
    if(params.INCLUDE_MACOS_X86_64 == true){
        selectedArches << 'x86_64'
    }
    if(params.INCLUDE_MACOS_ARM == true){
        selectedArches << 'arm64'
    }
    parallel([failFast: true] << pythonVersions.collectEntries{ pythonVersion ->
        def versionStageName = "Python ${pythonVersion} - Mac"
        return [
            "${versionStageName}": {
                stage(versionStageName){
                    stage("Single arch wheels for Python ${pythonVersion}"){
                        parallel([failFast: true] << allValidArches.collectEntries{ arch ->
                            def newArchStage = "MacOS - Python ${pythonVersion} - ${arch}: wheel"
                            return [
                                "${newArchStage}": {
                                    stage(newArchStage){
                                        if(selectedArches.contains(arch)){
                                            stage("Build Wheel (${pythonVersion} MacOS ${arch})"){
                                                node("mac && python3 && ${arch}"){
                                                    checkout scm
                                                    try{
                                                        withEnv(["UV_CONFIG_FILE=${createUnixUvConfig()}"]){
                                                            retry(3){
                                                                sh(label: 'Building wheel',
                                                                   script: "sh ./scripts/build_mac_wheel.sh ${pythonVersion}"
                                                                )
                                                            }
                                                        }
                                                        stash includes: 'dist/*.whl', name: "python${pythonVersion} mac ${arch} wheel"
                                                        wheelStashes << "python${pythonVersion} mac ${arch} wheel"
                                                        archiveArtifacts artifacts: 'dist/*.whl'
                                                    } finally {
                                                        sh "${tool(name: 'Default', type: 'git')} clean -dfx"
                                                    }
                                                }
                                            }
                                            def testSingleArchWheelStageName = "Test Wheel (${pythonVersion} MacOS ${arch})"
                                            stage(testSingleArchWheelStageName){
                                                if(params.TEST_PACKAGES == true){
                                                    retry(3){
                                                        node("mac && python3 && ${arch}"){
                                                            checkout scm
                                                            unstash "python${pythonVersion} mac ${arch} wheel"
                                                            try{
                                                                withEnv(["UV_CONFIG_FILE=${createUnixUvConfig()}"]){
                                                                    findFiles(glob: 'dist/*.whl').each{
                                                                        withEnv(["TOX_UV_PATH=${WORKSPACE}/venv/bin/uv"]){
                                                                            sh """python3 -m venv venv
                                                                                  venv/bin/python -m pip install --disable-pip-version-check uv
                                                                                  venv/bin/uv python install ${pythonVersion.replace('+gil','')}
                                                                               """
                                                                            def attempt = 0
                                                                            retry(2){
                                                                                attempt += 1
                                                                                withEnv([(attempt == 1) ? "UV_OFFLINE=1" : 'UV_OFFLINE=0']){
                                                                                    sh(label: "Running Tox: ${(attempt == 1) ? 'Offline' : 'Online'}",
                                                                                       script: """trap 'rm -rf .tox' EXIT
                                                                                                  venv/bin/uv run --frozen --only-group=tox-uv tox --installpkg ${it.path} -e py${pythonVersion.replace('.', '').replace('+gil', '')}
                                                                                               """
                                                                                    )
                                                                                }
                                                                            }
                                                                        }
                                                                    }
                                                                }
                                                                archiveArtifacts artifacts: 'dist/*.whl'
                                                            } finally {
                                                                sh "${tool(name: 'Default', type: 'git')} clean -dfx"
                                                            }
                                                        }
                                                    }
                                                } else {
                                                    Utils.markStageSkippedForConditional(testSingleArchWheelStageName)
                                                }
                                            }
                                        } else {
                                            Utils.markStageSkippedForConditional(newArchStage)
                                        }
                                    }
                                }
                            ]
                        })
                    }
                }
//                 Universal Wheels are not possible with the current method until
//                 https://github.com/matthew-brett/delocate/issues/279 is addressed
//                 def universal2BuildStageName = "Universal2 Wheel: Python ${pythonVersion}"
//                 stage("Universal2 Wheel: Python ${pythonVersion}"){
//                     if(params.INCLUDE_MACOS_X86_64 && params.INCLUDE_MACOS_ARM){
//                         stage('Make Universal2 wheel'){
//                             node("mac && python3") {
//                                 checkout scm
//                                 unstash "python${pythonVersion} mac arm64 wheel"
//                                 unstash "python${pythonVersion} mac x86_64 wheel"
//                                 def wheelNames = []
//                                 findFiles(excludes: '', glob: 'dist/*.whl').each{wheelFile ->
//                                     wheelNames.add(wheelFile.path)
//                                 }
//                                 try{
//                                     withEnv(["UV_CONFIG_FILE=${createUnixUvConfig()}"]){
//                                         sh(label: 'Make Universal2 wheel',
//                                            script: """python3 -m venv venv
//                                                       trap 'rm -rf venv' EXIT
//                                                       ./venv/bin/pip install --disable-pip-version-check uv
//                                                       ./venv/bin/uv run --frozen --only-group=package delocate-merge ${wheelNames.join(' ')} --verbose -w ./out/
//                                                       rm dist/*.whl
//                                                    """
//                                            )
//                                    }
//                                    def fusedWheel = findFiles(excludes: '', glob: 'out/*.whl')[0]
//                                    def props = readTOML( file: 'pyproject.toml')['project']
//                                    def universalWheel = "uiucprescon.imagevalidate-${props.version}-cp${pythonVersion.replace('.','').replace('+gil','')}-cp${pythonVersion.replace('.','').replace('+gil','')}-macosx_11_0_universal2.whl"
//                                    sh "mv ${fusedWheel.path} ./dist/${universalWheel}"
//                                    stash includes: 'dist/*.whl', name: "python${pythonVersion} mac-universal2 wheel"
//                                    wheelStashes << "python${pythonVersion} mac-universal2 wheel"
//                                    archiveArtifacts artifacts: 'dist/*.whl'
//                                 } finally {
//                                     sh "${tool(name: 'Default', type: 'git')} clean -dfx"
//                                }
//                             }
//                         }
//                         def testUniversal2WheelStageName = "Test Universal2 Python ${pythonVersion} Wheel"
//                         stage(testUniversal2WheelStageName){
//                             if(testPackages == true){
//                                 parallel([failFast: true] << allValidArches.collectEntries{ arch ->
//                                     def testWheelStageName = "Test Python ${pythonVersion} universal2 Wheel on ${arch} mac"
//                                     return [
//                                         "${testWheelStageName}": {
//                                             stage("Test Python ${pythonVersion} universal2 Wheel on ${arch} mac"){
//                                                 retry(3){
//                                                     node("mac && python3 && ${arch}"){
//                                                         checkout scm
//                                                         unstash "python${pythonVersion} mac-universal2 wheel"
//                                                         try{
//                                                             withEnv(["UV_CONFIG_FILE=${createUnixUvConfig()}"]){
//                                                                 sh """python3 -m venv venv
//                                                                       ./venv/bin/python -m pip install --disable-pip-version-check uv
//                                                                       ./venv/bin/uv python install ${pythonVersion.replace('+gil','')}
//                                                                   """
//                                                                 findFiles(glob: 'dist/*.whl').each{
//                                                                     withEnv(["TOX_UV_PATH=${WORKSPACE}/venv/bin/uv"]){
//                                                                         def attempt = 0
//                                                                         retry(2){
//                                                                             attempt += 1
//                                                                             withEnv([(attempt == 1) ? "UV_OFFLINE=1" : 'UV_OFFLINE=0']){
//                                                                                 sh(label: "Running Tox: ${(attempt == 1) ? 'Offline' : 'Online'}",
//                                                                                    script: """trap 'rm -rf .tox' EXIT
//                                                                                               venv/bin/uv run --frozen --only-group=tox-uv tox --installpkg ${it.path} -e py${pythonVersion.replace('.', '').replace('+gil', '')}
//                                                                                            """
//                                                                                 )
//                                                                             }
//                                                                         }
//                                                                     }
//                                                                 }
//                                                             }
//                                                             archiveArtifacts artifacts: 'dist/*.whl'
//                                                         } finally {
//                                                             sh "${tool(name: 'Default', type: 'git')} clean -dfx"
//                                                         }
//                                                     }
//                                                 }
//                                             }
//                                         }
//                                     ]
//                                 })
//                             } else {
//                                 Utils.markStageSkippedForConditional(testUniversal2WheelStageName)
//                             }
//                         }
//                     } else {
//                         Utils.markStageSkippedForConditional(universal2BuildStageName)
//                     }
//                 }
            }
        ]
        }
    )
}

def windows_wheels(pythonVersions, testPackages, params, wheelStashes, sharedPipCacheVolumeName){
    parallel([failFast: true] << pythonVersions.collectEntries{ pythonVersion ->
        def newStage = "Python ${pythonVersion} - Windows"
        [
            "${newStage}": {
                stage(newStage){
                    if(params.INCLUDE_WINDOWS_X86_64 == true){
                        stage("Build Wheel (${pythonVersion} Windows)"){
                            node('windows && docker && x86_64'){
                                def dockerImageName = "${currentBuild.fullProjectName}_${UUID.randomUUID().toString()}".replaceAll('-', '_').replaceAll('/', '_').replaceAll(' ', "").toLowerCase()
                                try{
                                    checkout scm
                                    try{
                                        retry(2){
                                            withEnv(["UV_CONFIG_FILE=${createWindowUVConfig()}"]){
                                                powershell(label: 'Building Wheel for Windows', script: "scripts/build_windows.ps1 -PythonVersion ${pythonVersion} -DockerImageName ${dockerImageName}")
                                            }
                                        }
                                        stash includes: 'dist/*.whl', name: "python${pythonVersion} windows wheel"
                                        wheelStashes << "python${pythonVersion} windows wheel"
                                        archiveArtifacts artifacts: 'dist/*.whl'
                                    } finally {
                                        bat "${tool(name: 'Default', type: 'git')} clean -dfx"
                                    }
                                } finally {
                                    powershell(
                                        label: 'Untagging Docker Image used',
                                        script: "docker image rm --no-prune ${dockerImageName}",
                                        returnStatus: true
                                    )
                                }
                            }
                        }
                        def wheelTestingStageName = "Test Wheel (${pythonVersion} Windows)"
                        stage(wheelTestingStageName){
                            if(testPackages == true){
                                retry(2){
                                    node('windows && docker'){
                                        checkout scm
                                        try{
                                            withEnv([
                                                'PIP_CACHE_DIR=C:\\Users\\ContainerAdministrator\\Documents\\pipcache',
                                                'UV_TOOL_DIR=C:\\Users\\ContainerAdministrator\\Documents\\uvtools',
                                                'UV_PYTHON_CACHE_DIR=C:\\Users\\ContainerAdministrator\\Documents\\uvpython',
                                                'UV_CACHE_DIR=C:\\Users\\ContainerAdministrator\\Documents\\uvcache',
                                            ]){
                                                docker.image(env.DEFAULT_PYTHON_DOCKER_IMAGE ? env.DEFAULT_PYTHON_DOCKER_IMAGE: 'python').inside(
                                                    "--label=purpose=ci " +
                                                    "--label \"absoluteUrl=${currentBuild.absoluteUrl}\" " +
                                                    "--label \"JOB_NAME=${env.JOB_NAME}\" " +
                                                    "--label \"BUILD_NUMBER=${currentBuild.number}\" " +
                                                    '--mount source=uv_python_cache_dir,target=C:\\Users\\ContainerAdministrator\\Documents\\uvpython ' +
                                                    '--mount source=msvc-runtime,target=c:\\msvc_runtime '+
                                                    '--mount source=uv_cache_dir,target=$UV_CACHE_DIR ' +
                                                    "--mount source=pipcache,target=${env:PIP_CACHE_DIR}"
                                                ){
                                                    installMSVCRuntime('c:\\msvc_runtime\\')
                                                    unstash "python${pythonVersion} windows wheel"
                                                    withEnv(["UV_CONFIG_FILE=${createWindowUVConfig()}"]){
                                                        bat """python -m pip install --disable-pip-version-check uv
                                                               uv python install ${pythonVersion.replace('+gil','')}
                                                            """
                                                        findFiles(glob: 'dist/*.whl').each{
                                                            def attempt = 0
                                                            retry(2){
                                                                attempt += 1
                                                                withEnv([(attempt == 1) ? "UV_OFFLINE=1" : 'UV_OFFLINE=0']){
                                                                    bat(
                                                                        label: "Running Tox: ${(attempt == 1) ? 'Offline' : 'Online'}",
                                                                        script: """uv run --frozen --only-group=tox-uv tox run -e py${pythonVersion.replace('.', '').replace('+gil', '')}  --installpkg ${it.path}
                                                                                   rmdir /s /q .tox
                                                                                   rmdir /s /q dist
                                                                                """
                                                                    )

                                                                }
                                                            }
                                                        }
                                                    }
                                                }
                                            }
                                        } finally {
                                            bat "${tool(name: 'Default', type: 'git')} clean -dfx"
                                        }
                                    }
                                }
                            } else {
                                Utils.markStageSkippedForConditional(wheelTestingStageName)
                            }
                        }
                    } else {
                        Utils.markStageSkippedForConditional(newStage)
                    }
                }
            }
        ]
    })
}


def linux_wheels(pythonVersions, testPackages, params, wheelStashes, sharedPipCacheVolumeName){
    def selectedArches = []
    def allValidArches = ['arm64', 'x86_64']
    if(params.INCLUDE_LINUX_ARM == true){
        selectedArches << 'arm64'
    }
    if(params.INCLUDE_LINUX_X86_64 == true){
        selectedArches << 'x86_64'
    }
    parallel([failFast: true] << pythonVersions.collectEntries{ pythonVersion ->
        def newVersionStage = "Python ${pythonVersion} - Linux"
        return [
            "${newVersionStage}": {
                stage(newVersionStage){
                    parallel([failFast: true] << allValidArches.collectEntries{ arch ->
                        def newStage = "Python ${pythonVersion} Linux ${arch} Wheel"
                        return [
                            "${newStage}": {
                                stage(newStage){
                                    if(selectedArches.contains(arch)){
                                        stage("Build Wheel (${pythonVersion} Linux ${arch})"){
                                            def dockerImageName = "${currentBuild.fullProjectName}_${UUID.randomUUID().toString()}".replaceAll('-', '_').replaceAll('/', '_').replaceAll(' ', "").toLowerCase()
                                            node("docker && linux && ${arch}"){
                                                checkout scm
                                                try{
                                                    withEnv(["UV_CONFIG_FILE=${createUnixUvConfig()}"]){
                                                        sh(label: 'Build manylinux Python wheel', script: "scripts/build_linux_wheels.sh --python-version=${pythonVersion} --docker-image-name=${dockerImageName}")
                                                    }
                                                    stash includes: 'dist/*manylinux*.*whl', name: "python${pythonVersion} linux-${arch} wheel"
                                                    wheelStashes << "python${pythonVersion} linux-${arch} wheel"
                                                    archiveArtifacts artifacts: 'dist/*.whl'
                                                } finally{
                                                    sh "${tool(name: 'Default', type: 'git')} clean -dfx"
                                                    sh(label:'untagging image',
                                                       script: """if [[ ! -z \$(docker images -q ${dockerImageName}) ]]; then
                                                                     docker rmi ${dockerImageName}
                                                                  fi
                                                               """
                                                       )
                                                }
                                            }
                                        }
                                        def testWheelStageName = "Test Wheel (${pythonVersion} Linux ${arch})"
                                        stage(testWheelStageName){
                                            if(testPackages == true){
                                                retry(2){
                                                    node("docker && linux && ${arch}"){
                                                        checkout scm
                                                        unstash "python${pythonVersion} linux-${arch} wheel"
                                                        try{
                                                            withEnv([
                                                                'PIP_CACHE_DIR=/tmp/pipcache',
                                                                'UV_TOOL_DIR=/tmp/uvtools',
                                                                'UV_PYTHON_CACHE_DIR=/tmp/uvpython',
                                                                'UV_CACHE_DIR=/tmp/uvcache',
                                                                "UV_CONFIG_FILE=${createUnixUvConfig()}",
                                                            ]){
                                                                docker.image('ghcr.io/astral-sh/uv:debian').inside(
                                                                    '--label=purpose=ci --label "JOB_NAME=$JOB_NAME" ' +
                                                                    "--label \"absoluteUrl=${currentBuild.absoluteUrl}\" " +
                                                                    "--label \"BUILD_NUMBER=${currentBuild.number}\" " +
                                                                    '--mount source=python-tmp-uiucpreson-imagevalidate,target=/tmp -e UV_CACHE_DIR=/tmp/uvcache ' +
                                                                    '--tmpfs /.local/share:exec'
                                                                ){
                                                                    sh "uv python install cpython-${pythonVersion.replace('+gil', '')}"
                                                                    def attempt = 0
                                                                    retry(2){
                                                                        attempt += 1
                                                                        withEnv([(attempt == 1) ? 'UV_OFFLINE=1' : 'UV_OFFLINE=0']){
                                                                            sh(
                                                                                label: "Testing with tox: ${(attempt == 1) ? 'Offline' : 'Online'}",
                                                                                script: "uv run --frozen --python=${pythonVersion} --only-group=tox-uv tox run -e py${pythonVersion.replace('.', '').replace('+gil', '')} --installpkg ${findFiles(glob:'dist/*.whl')[0].path}"
                                                                            )
                                                                        }
                                                                    }
                                                                }
                                                            }
                                                        } finally {
                                                            sh "${tool(name: 'Default', type: 'git')} clean -dfx"
                                                        }
                                                    }
                                                }
                                            } else {
                                                Utils.markStageSkippedForConditional(testWheelStageName)
                                            }
                                        }
                                    } else {
                                        Utils.markStageSkippedForConditional(newStage)
                                    }
                                }
                            }
                        ]
                    })
                }
            }
        ]
    })
}

def getLinuxSdistStages(params, supportedVersions){
    return supportedVersions.collectEntries{ pythonVersion ->
        def selectedArches = []
        def allValidArches = ['x86_64', 'arm64']
        if(params.INCLUDE_LINUX_X86_64 == true){
            selectedArches << 'x86_64'
        }
        if(params.INCLUDE_LINUX_ARM == true){
            selectedArches << 'arm64'
        }
        return allValidArches.collectEntries{ arch ->
            def newStageName = "Test sdist (Linux ${arch} - Python ${pythonVersion})"
            return [
                "${newStageName}": {
                    stage(newStageName){
                        if(selectedArches.contains(arch)){
                            node("linux && docker && ${arch}"){
                                checkout scm
                                retry(3){
                                    try{
                                        lock("docker build-${env.NODE_NAME}"){
                                            def dockerImage = docker.build(UUID.randomUUID().toString(), '-f ci/docker/linux/tox/Dockerfile --build-arg PIP_EXTRA_INDEX_URL --build-arg PIP_INDEX_URL --build-arg UV_INDEX_URL --build-arg UV_EXTRA_INDEX_URL --build-arg PIP_DOWNLOAD_CACHE=/.cache/pip --build-arg UV_CACHE_DIR=/.cache/uv --build-arg CONAN_CENTER_PROXY_V2_URL .')
                                            try{
                                                withEnv([
                                                    'PIP_CACHE_DIR=/tmp/pipcache',
                                                    'UV_TOOL_DIR=/tmp/uvtools',
                                                    'UV_PYTHON_CACHE_DIR=/tmp/uvpython',
                                                    'UV_CACHE_DIR=/tmp/uvcache'
                                                ]){
                                                    dockerImage.inside(
                                                        '--label=purpose=ci --label "JOB_NAME=$JOB_NAME" ' +
                                                        "--label \"absoluteUrl=${currentBuild.absoluteUrl}\" " +
                                                        "--label \"BUILD_NUMBER=${currentBuild.number}\" " +
                                                        '--mount source=python-tmp-uiucpreson-imagevalidate,target=/tmp -e UV_CACHE_DIR=/tmp/uvcache ' +
                                                        '--tmpfs /tmp_venv:exec -e UV_PROJECT_ENVIRONMENT=/tmp_venv ' +
                                                        '--tmpfs /.local/share:exec ' +
                                                        '--tmpfs /tmp_tox:exec -e TOX_WORK_DIR=/tmp_tox'
                                                    ){
                                                        sh "uv python install ${pythonVersion.replace('+gil','')}"
                                                        unstash 'python sdist'
                                                        sh 'mkdir -p logs'
                                                        withEnv(["UV_CONFIG_FILE=${createUnixUvConfig()}"]){
                                                            findFiles(glob: 'dist/*.tar.gz').each{
                                                                withEnv(["TOX_RESULT_JSON_PATH=${WORKSPACE}/logs/tox_result-sdist-linux-${arch}-${pythonVersion}.json"]){
                                                                    try{
                                                                        def attempt = 0
                                                                        retry(2){
                                                                            attempt += 1
                                                                            withEnv([(attempt == 1) ? 'UV_OFFLINE=1' : 'UV_OFFLINE=0']){
                                                                                sh(
                                                                                    label: "Running Tox: ${(attempt == 1) ? 'Offline' : 'Online'}",
                                                                                    script: "uv run --frozen --only-group=tox-uv tox run --installpkg ${it.path} --workdir ./.tox -e py${pythonVersion.replace('.', '').replace('+gil','')} --result-json=${env.TOX_RESULT_JSON_PATH}"
                                                                                )
                                                                            }
                                                                        }
                                                                    } catch(e){
                                                                        if(fileExists("${env.TOX_RESULT_JSON_PATH}")){
                                                                            archiveArtifacts artifacts: 'logs/*.json'
                                                                            echo(readFile("${env.TOX_RESULT_JSON_PATH}"))
                                                                        } else {
                                                                            echo "Tox failed but no result json found at ${TOX_RESULT_JSON_PATH}"
                                                                        }
                                                                        sh 'rm -rf ./.tox'
                                                                        throw e
                                                                    }
                                                                }
                                                            }
                                                        }
                                                    }
                                                }
                                            } finally {
                                                sh "docker rmi --no-prune ${dockerImage.id}"
                                            }
                                        }
                                    } finally {
                                        sh "${tool(name: 'Default', type: 'git')} clean -dfx"
                                    }
                                }
                            }
                        } else {
                            Utils.markStageSkippedForConditional(newStageName)
                        }
                    }
                }
            ]
        }
    }
}
def getWindowsSdistStages(params, supportedVersions){
    return supportedVersions.collectEntries{ pythonVersion ->
        def selectedArches = []
        def allValidArches = ['x86_64']
        if(params.INCLUDE_WINDOWS_X86_64 == true){
            selectedArches << 'x86_64'
        }
        return allValidArches.collectEntries{ arch ->
            def newStageName = "Test sdist (Windows ${arch} - Python ${pythonVersion})"
            return [
                "${newStageName}": {
                    stage(newStageName){
                        if(selectedArches.contains(arch)){
                            retry(2){
                                node("windows && docker && ${arch}"){
                                    def dockerImage
                                    try{
                                        checkout scm
                                        lock("docker build-${env.NODE_NAME}"){
                                            def dockerImageName = "${currentBuild.fullProjectName}_${UUID.randomUUID().toString()}".replaceAll('-', '_').replaceAll('/', '_').replaceAll(' ', "").toLowerCase()
                                            dockerImage = docker.build(dockerImageName, '-f scripts/resources/windows/Dockerfile --label=purpose=ci --build-arg PIP_DOWNLOAD_CACHE=c:/users/ContainerAdministrator/appdata/local/pip --build-arg UV_INDEX_URL --build-arg UV_EXTRA_INDEX_URL --build-arg CONAN_CENTER_PROXY_V2_URL --build-arg UV_CACHE_DIR=c:/users/ContainerAdministrator/appdata/local/uv' + (env.DEFAULT_DOCKER_DOTNET_SDK_BASE_IMAGE ? " --build-arg FROM_IMAGE=${env.DEFAULT_DOCKER_DOTNET_SDK_BASE_IMAGE} ": ' ') + '.')
                                        }
                                        withEnv([
                                            'UV_PYTHON_CACHE_DIR=C:\\Users\\ContainerAdministrator\\Documents\\uvpython',
                                            'PIP_CACHE_DIR=C:\\Users\\ContainerAdministrator\\Documents\\pipcache',
                                            'UV_CACHE_DIR=C:\\Users\\ContainerAdministrator\\Documents\\cache\\uvcache',
                                        ]){
                                            dockerImage.inside(
                                                '--label=purpose=ci --label "JOB_NAME=$JOB_NAME" ' +
                                                "--label \"absoluteUrl=${currentBuild.absoluteUrl}\" " +
                                                "--label \"BUILD_NUMBER=${currentBuild.number}\" " +
                                                '--mount type=volume,source=uv_python_cache_dir,target=$UV_PYTHON_CACHE_DIR ' +
                                                '--mount type=volume,source=uv_cache_dir,target=$UV_CACHE_DIR ' +
                                                "--mount type=volume,source=pipcache,target=${env:PIP_CACHE_DIR}"
                                            ){
                                                unstash 'python sdist'
                                                withEnv(["UV_CONFIG_FILE=${createWindowUVConfig()}"]){
                                                    bat "uv python install ${pythonVersion.replace('+gil','')}"
                                                    powershell('New-Item -Path ".\\logs" -ItemType Directory')
                                                    findFiles(glob: 'dist/*.tar.gz').each{
                                                        withEnv(["TOX_RESULT_JSON_PATH=${WORKSPACE}\\logs\\tox_result-sdist-windows-${pythonVersion}.json"]){
                                                            try{
                                                                def attempt = 0
                                                                retry(2){
                                                                    attempt += 1
                                                                    withEnv([(attempt == 1) ? "UV_OFFLINE=1" : 'UV_OFFLINE=0']){
                                                                        bat(
                                                                            label: "Running Tox: ${(attempt == 1) ? 'Offline' : 'Online'}",
                                                                            script: "uv run --frozen --python=${pythonVersion} --only-group=tox-uv tox run --workdir %TEMP%\\.tox --installpkg ${it.path} -e py${pythonVersion.replace('.', '').replace('+gil','')} -vv --result-json=%TOX_RESULT_JSON_PATH%"
                                                                        )
                                                                    }
                                                                }
                                                            } catch(e){
                                                                if(fileExists("${env.TOX_RESULT_JSON_PATH}")){
                                                                    archiveArtifacts artifacts: 'logs/*.json'
                                                                    echo(readFile("${env.TOX_RESULT_JSON_PATH}"))
                                                                } else {
                                                                    echo "Tox failed but no result json found at ${TOX_RESULT_JSON_PATH}"
                                                                }
                                                                powershell(
                                                                    label: 'Removing temp directory',
                                                                    script: 'Remove-Item -Path ${Env:TEMP}\\.tox -Recurse -Force -ErrorAction SilentlyContinue'
                                                                )
                                                                throw e
                                                            }
                                                        }
                                                    }
                                                }
                                            }
                                        }
                                    } finally {
                                        powershell(
                                            label: 'Untagging Docker Image used',
                                            script: "docker image rm --no-prune ${dockerImage.imageName()}",
                                            returnStatus: true
                                        )
                                        bat "${tool(name: 'Default', type: 'git')} clean -dfx"
                                    }
                                }
                            }
                        } else {
                            Utils.markStageSkippedForConditional(newStageName)
                        }
                    }
                }
            ]
        }
    }
}

def getMacSdistStages(params, supportedVersions){
    return supportedVersions.collectEntries{ pythonVersion ->
        def selectedArches = []
        def allValidArches = ['x86_64', 'arm64']
        if(params.INCLUDE_MACOS_X86_64 == true){
            selectedArches << 'x86_64'
        }
        if(params.INCLUDE_MACOS_ARM == true){
            selectedArches << 'arm64'
        }
        return allValidArches.collectEntries{ arch ->
            def newStageName = "Test sdist (MacOS ${arch} - Python ${pythonVersion})"
            return [
                "${newStageName}": {
                    if(selectedArches.contains(arch)){
                        stage("Test sdist (MacOS ${arch} - Python ${pythonVersion})"){
                            node("mac && python3 && ${arch}"){
                                checkout scm
                                retry(3){
                                    try{
                                        unstash 'python sdist'
                                        sh 'mkdir -p logs'
                                        withEnv(["UV_CONFIG_FILE=${createUnixUvConfig()}"]){
                                            findFiles(glob: 'dist/*.tar.gz').each{
                                                withEnv([
                                                    "TOX_UV_PATH=${WORKSPACE}/venv/bin/uv",
                                                    "TOX_RESULT_JSON_PATH=${WORKSPACE}/logs/tox_result-macos-${arch}-sdist-${pythonVersion}.json"
                                                ]){
                                                    try{
                                                        sh """python3 -m venv venv
                                                              venv/bin/python -m pip install --disable-pip-version-check uv
                                                              venv/bin/uv python install cpython-${pythonVersion.replace('+gil','')}
                                                           """
                                                        def attempt = 0
                                                        retry(2){
                                                            attempt += 1
                                                            withEnv([(attempt == 1) ? 'UV_OFFLINE=1' : 'UV_OFFLINE=0']){
                                                                sh(label: "Running Tox: ${(attempt == 1) ? 'Offline' : 'Online'}",
                                                                   script: "CONAN_REVISIONS_ENABLED=1  venv/bin/uv run --frozen --only-group=tox-uv tox run --installpkg ${it.path} -e py${pythonVersion.replace('.', '').replace('+gil', '')} --result-json=${TOX_RESULT_JSON_PATH}"
                                                                )
                                                            }
                                                        }
                                                    } catch(e){
                                                        if(fileExists("${env.TOX_RESULT_JSON_PATH}")){
                                                            archiveArtifacts artifacts: 'logs/*.json'
                                                            echo(readFile("${env.TOX_RESULT_JSON_PATH}"))
                                                        } else {
                                                            echo "Tox failed but no result json found at ${TOX_RESULT_JSON_PATH}"
                                                        }
                                                        sh 'rm -rf ./.tox'
                                                        sh 'rm -rf ./venv'
                                                        throw e
                                                    }
                                                }
                                            }
                                        }
                                    } finally {
                                        sh "${tool(name: 'Default', type: 'git')} clean -dfx"
                                    }
                                }
                            }
                        }
                    } else {
                        Utils.markStageSkippedForConditional(newStageName)
                    }
                }
            ]
        }
    }
}

def wheelStashes = []

def get_sonarqube_unresolved_issues(report_task_file){
    script{
        if(! fileExists(report_task_file)){
            error "Could not find ${report_task_file}"
        }
        def props = readProperties  file: report_task_file
        if(! props['serverUrl'] || ! props['projectKey']){
            error "Could not find serverUrl or projectKey in ${report_task_file}"
        }
        def response = httpRequest url : props['serverUrl'] + '/api/issues/search?componentKeys=' + props['projectKey'] + '&resolved=no'
        def outstandingIssues = readJSON text: response.content
        return outstandingIssues
    }
}

@NonCPS
def getExclusions(config){
    (config['supporting']['exclusions'] ?: []).collect{ exclusion ->
        return exclusion.collect{ component ->
            return ["name": component['name'], "values": component['values']]
        }
    }
}

def getConfig(){
    def configData = [:]
    node(){
        checkout scm
        def configID = 'uiucprescon_imagevalidate_pipeline_config'
        def defaultConfigFile = 'ci/jenkins/jenkins_config.json'
        try{
            configFileProvider([configFile(fileId: configID, variable: 'config_file')]) {
                echo "Using configuration from: \"$configID\""
                configData = readJSON( file: config_file)
            }
        } catch (e){
            echo "Using default configuration in ${defaultConfigFile}. To override, create a new config file in Jenkins with id: \"${configID}\""
            configData = readJSON( file: defaultConfigFile)
        }
    }
    configData['supporting']['exclusions'] = getExclusions(configData)
    return configData
}

def config = getConfig()
pipeline {
    agent none
    options {
        timeout(time: 1, unit: 'DAYS')
    }
    parameters {
        booleanParam(name: 'RUN_CHECKS', defaultValue: true, description: 'Run checks on code')
        booleanParam(name: 'RUN_MEMCHECK', defaultValue: false, description: 'Run Memcheck. NOTE: This can be very slow.')
        booleanParam(name: 'TEST_RUN_TOX', defaultValue: false, description: 'Run Tox Tests')
        booleanParam(name: 'USE_SONARQUBE', defaultValue: true, description: 'Send data test data to SonarQube')
        credentials(name: 'SONARCLOUD_TOKEN', credentialType: 'org.jenkinsci.plugins.plaincredentials.impl.StringCredentialsImpl', defaultValue: 'sonarcloud_token', required: false)
        booleanParam(name: 'BUILD_PACKAGES', defaultValue: false, description: 'Build Python packages')
        booleanParam(name: 'TEST_PACKAGES', defaultValue: true, description: 'Test Python packages by installing them and running tests on the installed package')
        booleanParam(name: 'INCLUDE_LINUX_ARM', defaultValue: false, description: 'Include ARM architecture for Linux')
        booleanParam(name: 'INCLUDE_LINUX_X86_64', defaultValue: true, description: 'Include x86_64 architecture for Linux')
        booleanParam(name: 'INCLUDE_MACOS_ARM', defaultValue: false, description: 'Include ARM(m1) architecture for Mac')
        booleanParam(name: 'INCLUDE_MACOS_X86_64', defaultValue: false, description: 'Include x86_64 architecture for Mac')
        booleanParam(name: 'INCLUDE_WINDOWS_X86_64', defaultValue: false, description: 'Include x86_64 architecture for Windows')
        booleanParam(name: 'DEPLOY_PYPI', defaultValue: false, description: 'Deploy to pypi')
        booleanParam(name: 'DEPLOY_DOCS', defaultValue: false, description: 'Update online documentation. Release Branch Only')
    }
    stages {
        stage('Building and Testing'){
            when{
                anyOf{
                    equals expected: true, actual: params.RUN_CHECKS
                    equals expected: true, actual: params.TEST_RUN_TOX
                    equals expected: true, actual: params.DEPLOY_DOCS
                }
            }
            stages{
                stage('Build and Testing'){
                    agent {
                        dockerfile {
                            filename 'ci/docker/linux/jenkins/Dockerfile'
                            label 'linux && docker && x86_64'
                            additionalBuildArgs '--build-arg PIP_EXTRA_INDEX_URL --build-arg UV_EXTRA_INDEX_URL --build-arg CONAN_CENTER_PROXY_V2_URL'
                            args "--label=purpose=ci --label \"absoluteUrl=${currentBuild.absoluteUrl}\" --label \"JOB_NAME=${env.JOB_NAME}\" --label \"BUILD_NUMBER=${currentBuild.number}\" -v ${SHARED_PIP_CACHE_VOLUME_NAME}:/tmp/pipcache  --tmpfs /.config:exec --tmpfs /.tree-sitter:exec --tmpfs /tmp_venv:exec -e UV_PROJECT_ENVIRONMENT=/tmp_venv --mount source=python-tmp-uiucpreson-imagevalidate,target=/tmp --tmpfs /myhome:exec -e HOME=/myhome"
                        }
                    }
                    environment{
                        PIP_CACHE_DIR='/tmp/pipcache'
                        UV_TOOL_DIR='/tmp/uvtools'
                        UV_PYTHON_CACHE_DIR='/tmp/uvpython'
                        UV_CACHE_DIR='/tmp/uvcache'
                        UV_CONFIG_FILE=createUnixUvConfig()
                        UV_PYTHON = "${config['default_python_version']}"
                    }
                    options {
                      retry(conditions: [agent()], count: 3)
                    }
                    stages{
                        stage('Setup'){
                            stages{
                                stage('Loading Reference Build Information'){
                                    steps{
                                        mineRepository()
                                    }
                                }
                                stage('Setup Testing Environment'){
                                    steps{
                                        sh(
                                            label: 'Create virtual environment',
                                            script: 'uv sync --frozen --group ci --no-install-project'
                                       )
                                    }
                                }
                                stage('Installing project as editable package'){
                                    steps{
                                        sh(
                                            label: 'Install package in development mode',
                                            script: 'VIRTUAL_ENV=$UV_PROJECT_ENVIRONMENT CFLAGS="--coverage" uv pip install -e .'
                                            )
                                    }
                                }
                            }
                        }
                        stage('Sphinx Documentation'){
                            steps {
                                sh(
                                    label: 'Building docs',
                                    script: 'uv run sphinx-build -b html docs/source build/docs/html -d build/docs/doctrees -v -w logs/build_sphinx.log -W --keep-going'
                                )
                            }
                            post{
                                always {
                                    recordIssues(tools: [sphinxBuild(name: 'Sphinx Documentation Build', pattern: 'logs/build_sphinx.log')])
                                    archiveArtifacts artifacts: 'logs/build_sphinx.log'
                                    script{
                                        def props = readTOML( file: 'pyproject.toml')['project']
                                        zip archive: true, dir: 'build/docs/html', glob: '', zipFile: "dist/${props.name}-${props.version}.doc.zip"
                                    }
                                    stash includes: 'dist/*.doc.zip,build/docs/html/**', name: 'DOCS_ARCHIVE'
                                    publishHTML(
                                        [
                                            allowMissing: false,
                                            alwaysLinkToLastBuild: false,
                                            keepAll: false, reportDir: 'build/docs/html',
                                            reportFiles: 'index.html',
                                            reportName: 'Documentation',
                                            reportTitles: ''
                                        ]
                                    )
                                }
                           }
                       }
                        stage('Code Quality'){
                            when{
                                equals expected: true, actual: params.RUN_CHECKS
                            }
                            stages{
                                stage('Build C++ Tests'){
                                    steps{
                                        tee('logs/cmake-build.log'){
                                            sh(label: 'Compiling CPP Code',
                                               script: '''uv run conan install conanfile.py -of build/cpp --build=missing -pr:b=default
                                                          uv run cmake --preset conan-release -B build/cpp \
                                                            -Wdev \
                                                            -DCMAKE_EXPORT_COMPILE_COMMANDS:BOOL=ON \
                                                            -DCMAKE_POSITION_INDEPENDENT_CODE:BOOL=true \
                                                            -DSAMPLE_IMAGES_ARCHIVE=${SAMPLE_IMAGES_ARCHIVE} \
                                                            -DBUILD_TESTING:BOOL=true \
                                                            -DCMAKE_CXX_FLAGS="-fno-inline -fno-omit-frame-pointer -fprofile-arcs -ftest-coverage -Wall -Wextra" \
                                                            -DMEMORYCHECK_COMMAND=$(which drmemory) \
                                                            -DMEMORYCHECK_COMMAND_OPTIONS="-check_uninit_blacklist libopenjp2.so.7"
                                                          build-wrapper-linux --out-dir build/build_wrapper_output_directory uv run cmake --build build/cpp -j $(grep -c ^processor /proc/cpuinfo) --config Debug
                                                          '''
                                            )
                                        }
                                    }
                                    post{
                                        failure{
                                            sh 'ls -la build/cpp'
                                        }
                                        always{
                                            archiveArtifacts artifacts: 'logs/*'
                                            recordIssues(
                                                 tools: [
                                                     gcc(pattern: 'logs/cmake-build.log'),
                                                     [$class: 'Cmake', pattern: 'logs/cmake-build.log']
                                                 ]
                                            )
                                        }
                                    }
                                }
                                stage('Run Testing'){
                                    parallel {
                                        stage('C++ Unit Tests'){
                                            steps{
                                                sh(label: 'Running CTest',
                                                   script: '''cd build/cpp
                                                              uv run ctest --output-on-failure --no-compress-output -T Test
                                                           '''
                                                )
                                            }
                                            post{
                                                always{
                                                    xunit(
                                                       testTimeMargin: '3000',
                                                       thresholdMode: 1,
                                                       thresholds: [
                                                           failed(),
                                                           skipped()
                                                       ],
                                                       tools: [
                                                           CTest(
                                                               deleteOutputFiles: true,
                                                               failIfNotNew: true,
                                                               pattern: 'build/cpp/Testing/**/*.xml',
                                                               skipNoTestFiles: true,
                                                               stopProcessingIfError: true
                                                           )
                                                       ]
                                                   )
                                                   sh 'mkdir -p reports && uv run gcovr --filter src/uiucprescon/imagevalidate --exclude-directories build/cpp/_deps/ --print-summary  --xml -o reports/coverage_cpp.xml'
                                                   stash(includes: 'reports/coverage_cpp.xml', name: 'CPP_COVERAGE_REPORT')
                                                }
                                            }
                                        }
                                        stage('Clang Tidy Analysis') {
                                            steps{
                                                tee('logs/clang-tidy.log') {
                                                    sh(label: 'Run Clang Tidy', script: 'run-clang-tidy -clang-tidy-binary $(which clang-tidy) -p $WORKSPACE/build/cpp/ ./src/uiucprescon/imagevalidate' )
                                                }
                                            }
                                            post{
                                                always {
                                                    recordIssues(tools: [clangTidy(pattern: 'logs/clang-tidy.log')])
                                                }
                                            }
                                        }
                                        stage('CPP Check'){
                                            steps{
                                                writeFile(
                                                    file: 'cppcheck_exclusions.txt',
                                                    text: "*:${WORKSPACE}/build/cpp/_deps/*"
                                                )
                                                catchError(buildResult: 'SUCCESS', message: 'cppcheck found issues', stageResult: 'UNSTABLE') {
                                                    sh(label: 'Running cppcheck',
                                                       script: 'cppcheck --error-exitcode=1 --project=build/cpp/compile_commands.json --enable=all -i build/cpp/_deps  --inline-suppr --xml --xml-version=2 --output-file=logs/cppcheck_debug.xml --suppress=missingIncludeSystem --suppressions-list=cppcheck_exclusions.txt --check-config'
                                                       )
                                                }
                                            }
                                            post{
                                                always {
                                                    recordIssues(
                                                        filters: [
                                                             excludeType('unmatchedSuppression')
                                                        ],
                                                        tools: [
                                                            cppCheck(pattern: 'logs/cppcheck_debug.xml')
                                                        ]
                                                    )
                                                }
                                            }
                                        }
                                        stage('MemCheck'){
                                            when{
                                                equals expected: true, actual: params.RUN_MEMCHECK
                                            }
                                            steps{
                                                timeout(15){
                                                    sh(
                                                      label: 'Running memcheck',
                                                      script: '(cd build/cpp && uv run ctest -T memcheck -j $(grep -c ^processor /proc/cpuinfo) )'
                                                    )
                                                }
                                            }
                                            post{
                                                always{
                                                    recordIssues(
                                                        tools: [
                                                            drMemory(pattern: 'build/cpp/Testing/Temporary/DrMemory/**/results.txt')
                                                            ]
                                                    )
                                                    archiveArtifacts allowEmptyArchive: true, artifacts: 'build/cpp/Testing/Temporary/DrMemory/**/results.txt'
                                                }
                                            }
                                        }
                                        stage('Run PyTest Unit Tests'){
                                            steps{
                                                catchError(buildResult: 'UNSTABLE', message: 'Did not pass all pytest tests', stageResult: 'UNSTABLE') {
                                                    sh(
                                                        label: 'Running Pytest',
                                                        script:'''mkdir -p reports/coverage
                                                                  uv run coverage run --parallel-mode --source=src -m pytest --junitxml=reports/pytest.xml --integration
                                                               '''
                                                   )
                                               }
                                            }
                                            post {
                                                always {
                                                    junit 'reports/pytest.xml'
                                                }
                                            }
                                        }
                                        stage('pyDocStyle'){
                                            steps{
                                                catchError(buildResult: 'SUCCESS', message: 'Did not pass all pyDocStyle tests', stageResult: 'UNSTABLE') {
                                                    sh(
                                                        label: 'Run pydocstyle',
                                                        script: 'uv run pydocstyle src/uiucprescon/imagevalidate > reports/pydocstyle-report.txt'
                                                    )
                                                }
                                            }
                                            post {
                                                always{
                                                    recordIssues(tools: [pyDocStyle(pattern: 'reports/pydocstyle-report.txt')])
                                                }
                                            }
                                        }
                                        stage('Run Doctest Tests'){
                                           steps {
                                               catchError(buildResult: 'SUCCESS', message: 'Doctest found issues', stageResult: 'UNSTABLE') {
                                                   sh( label: 'Running Doctest',
                                                       script: '''uv run coverage run --parallel-mode --source=src -m sphinx -b doctest docs/source build/docs -d build/docs/doctrees -v
                                                                  mkdir -p reports
                                                                  mv build/docs/output.txt reports/doctest.txt
                                                                  '''
                                                       )
                                               }
                                           }
                                        }
                                        stage('Audit Lockfile Dependencies'){
                                            steps{
                                                catchError(buildResult: 'UNSTABLE', message: 'uv audit found issues', stageResult: 'UNSTABLE') {
                                                    sh 'uv audit'
                                                }
                                            }
                                        }
                                        stage('Task Scanner'){
                                            steps{
                                                recordIssues(tools: [taskScanner(highTags: 'FIXME', includePattern: 'src/**/*.py', normalTags: 'TODO')])
                                            }
                                        }
                                        stage('Run MyPy Static Analysis') {
                                            steps{
                                                catchError(buildResult: 'SUCCESS', message: 'MyPy found issues', stageResult: 'UNSTABLE') {
                                                    sh(
                                                        label: 'Running Mypy',
                                                        script: '''mkdir -p logs
                                                                   uv run mypy -p uiucprescon.imagevalidate --html-report reports/mypy/html > logs/mypy.log
                                                                '''
                                                   )
                                                }
                                            }
                                            post {
                                                always {
                                                    recordIssues(tools: [myPy(name: 'MyPy', pattern: 'logs/mypy.log')])
                                                    publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, keepAll: false, reportDir: 'reports/mypy/html/', reportFiles: 'index.html', reportName: 'MyPy HTML Report', reportTitles: ''])
                                                }
                                            }
                                        }
                                        stage('Run Flake8 Static Analysis') {
                                            steps{
                                                catchError(buildResult: 'SUCCESS', message: 'Flake8 found issues', stageResult: 'UNSTABLE') {
                                                    sh 'uv run flake8 src --format=pylint --tee --output-file=logs/flake8.log'
                                                }
                                            }
                                            post {
                                                always {
                                                    recordIssues(tools: [flake8(name: 'Flake8', pattern: 'logs/flake8.log')])
                                                }
                                            }
                                        }
                                        stage('Run Pylint Static Analysis') {
                                            steps{
                                                catchError(buildResult: 'SUCCESS', message: 'Pylint found issues', stageResult: 'UNSTABLE') {
                                                    sh(
                                                        script: '''mkdir -p logs
                                                                   mkdir -p reports
                                                                   uv run pylint src/uiucprescon/imagevalidate -r n --msg-template="{path}:{line}: [{msg_id}({symbol}), {obj}] {msg}" > reports/pylint.txt
                                                                ''',
                                                        label: 'Running pylint'
                                                    )
                                                }
                                            }
                                            post{
                                                always {
                                                    recordIssues(tools: [pyLint(pattern: 'reports/pylint.txt')])
                                                }
                                            }
                                        }
                                    }
                                    post{
                                        always{
                                            sh(label: 'combining coverage data',
                                               script: '''uv run coverage combine
                                                          uv run coverage xml -o ./reports/coverage-python.xml
                                                          uv run gcovr --filter src/uiucprescon/imagevalidate --exclude-directories build/cpp/_deps/ --print-summary --xml -o reports/coverage-c-extension.xml
                                                       '''
                                            )
                                            recordCoverage(tools: [[parser: 'COBERTURA', pattern: 'reports/coverage*.xml']])
                                        }
                                    }
                                }
                                stage('Sonarcloud Analysis'){
                                    options{
                                        lock('uiucprescon.imagevalidate-sonarscanner')
                                    }
                                    environment{
                                        VERSION="${readTOML( file: 'pyproject.toml')['project'].version}"
                                        SONAR_USER_HOME='/tmp/sonar'
                                    }
                                    when{
                                        allOf{
                                            equals expected: true, actual: params.USE_SONARQUBE
                                            expression{
                                                try{
                                                    withCredentials([string(credentialsId: params.SONARCLOUD_TOKEN, variable: 'dddd')]) {
                                                        echo 'Found credentials for sonarqube'
                                                    }
                                                } catch(e){
                                                    return false
                                                }
                                                return true
                                            }
                                        }
                                        beforeOptions true
                                    }
                                    steps{
                                        sh(
                                            label: 'Preparing c++ coverage data available for SonarQube',
                                            script: '''mkdir -p build/coverage
                                                       find ./build -name '*.gcno' -exec gcov {} -p --source-prefix=$WORKSPACE/ \\;
                                                       mv *.gcov build/coverage/
                                                    '''
                                        )
                                        milestone 1
                                        script{
                                            withSonarQubeEnv(installationName:'sonarcloud', credentialsId: params.SONARCLOUD_TOKEN) {
                                                withCredentials([string(credentialsId: params.SONARCLOUD_TOKEN, variable: 'token')]) {
                                                    if (env.CHANGE_ID){
                                                        sh(
                                                            label: 'Running Sonar Scanner',
                                                            script: "uv run pysonar -t \$token -Dsonar.projectVersion=\$VERSION -Dsonar.buildString=\"${env.BUILD_TAG}\" -Dsonar.pullrequest.key=${env.CHANGE_ID} -Dsonar.pullrequest.base=${env.CHANGE_TARGET} -Dsonar.cfamily.cache.enabled=false -Dsonar.cfamily.threads=\$(grep -c ^processor /proc/cpuinfo) -Dsonar.cfamily.build-wrapper-output=build/build_wrapper_output_directory -Dsonar.python.pylint.reportPaths=reports/pylint.txt"
                                                            )
                                                    } else {
                                                        sh(
                                                            label: 'Running Sonar Scanner',
                                                            script: "uv run pysonar -t \$token -Dsonar.projectVersion=\$VERSION -Dsonar.buildString=\"${env.BUILD_TAG}\" -Dsonar.branch.name=${env.BRANCH_NAME} -Dsonar.cfamily.cache.enabled=false -Dsonar.cfamily.threads=\$(grep -c ^processor /proc/cpuinfo) -Dsonar.cfamily.build-wrapper-output=build/build_wrapper_output_directory -Dsonar.python.pylint.reportPaths=reports/pylint.txt"
                                                            )
                                                    }
                                                }
                                            }
                                            timeout(time: 1, unit: 'HOURS') {
                                                def sonarqube_result = waitForQualityGate(abortPipeline: false)
                                                if (sonarqube_result.status != 'OK') {
                                                    unstable "SonarQube quality gate: ${sonarqube_result.status}"
                                                }
                                                if(env.BRANCH_IS_PRIMARY){
                                                    writeJSON(file: 'reports/sonar-report.json', json: get_sonarqube_unresolved_issues('.sonar/report-task.txt'))
                                                }
                                            }
                                        }
                                    }
                                    post {
                                        always{
                                            script{
                                                if(fileExists('reports/sonar-report.json')){
                                                    stash includes: 'reports/sonar-report.json', name: 'SONAR_REPORT'
                                                    archiveArtifacts allowEmptyArchive: true, artifacts: 'reports/sonar-report.json'
                                                    recordIssues(tools: [sonarQube(pattern: 'reports/sonar-report.json')])
                                                }
                                            }
                                        }
                                    }
                                }
                            }
                            post{
                                cleanup{
                                    cleanWs(
                                        patterns: [
                                            [pattern: '.venv/', type: 'INCLUDE'],
                                            [pattern: 'venv/', type: 'INCLUDE'],
                                            [pattern: 'logs/', type: 'INCLUDE'],
                                            [pattern: 'reports', type: 'INCLUDE'],
                                        ]
                                    )
                                }
                            }
                        }
                    }
                }
                stage('Run Tox'){
                    when{
                        equals expected: true, actual: params.TEST_RUN_TOX
                    }
                    parallel{
                        stage('Linux'){
                            environment{
                                PIP_CACHE_DIR='/tmp/docker_cache/.cache/pip'
                                UV_TOOL_DIR='/tmp/uvtools'
                                UV_PYTHON_CACHE_DIR='/tmp/uvpython'
                                UV_CACHE_DIR='/tmp/uvcache'
                            }
                            when{
                                expression {return nodesByLabel('linux && docker').size() > 0}
                            }
                            steps{
                                script{
                                    def envs = []
                                    node('docker && linux'){
                                        try{
                                            checkout scm
                                            timeout(10){
                                                docker.image('ghcr.io/astral-sh/uv:debian').inside(
                                                    '--label=purpose=ci --label "JOB_NAME=$JOB_NAME" ' +
                                                    "--label \"absoluteUrl=${currentBuild.absoluteUrl}\" " +
                                                    "--label \"BUILD_NUMBER=${currentBuild.number}\" " +
                                                    '--mount source=python-tmp-uiucpreson-imagevalidate,target=/tmp -e UV_CACHE_DIR=/tmp/uvcache ' +
                                                    '--tmpfs /tmp_toxworkingdir:exec -e TOX_WORK_DIR=/tmp_toxworkingdir'
                                                ){
                                                    withEnv(["UV_CONFIG_FILE=${createUnixUvConfig()}"]){
                                                        envs = sh(
                                                            label: 'Get tox environments',
                                                            script: 'uv run --frozen --quiet --only-group=tox --isolated tox list -d --no-desc',
                                                            returnStdout: true,
                                                        ).trim().split('\n')
                                                    }
                                                }
                                            }
                                        } finally{
                                            sh "${tool(name: 'Default', type: 'git')} clean -dfx"
                                        }
                                    }
                                    parallel(
                                        envs.collectEntries{toxEnv ->
                                            def version = toxEnv.replaceAll(/py(\d)(\d+)/, '$1.$2')
                                            [
                                                "Tox Environment: ${toxEnv}",
                                                {
                                                    retry(3){
                                                        node('docker && linux'){
                                                            def image
                                                            checkout scm
                                                            timeout(120){
                                                                lock("${env.JOB_NAME} - ${env.NODE_NAME}"){
                                                                    image = docker.build(UUID.randomUUID().toString(), '-f ci/docker/linux/tox/Dockerfile --build-arg PIP_EXTRA_INDEX_URL --build-arg PIP_INDEX_URL --build-arg UV_EXTRA_INDEX_URL --build-arg UV_INDEX_URL --build-arg PIP_DOWNLOAD_CACHE=/.cache/pip --build-arg UV_CACHE_DIR=/.cache/uv --build-arg CONAN_CENTER_PROXY_V2_URL .')
                                                                }
                                                            }
                                                            try{
                                                                timeout(30){
                                                                    image.inside(
                                                                        '--label=purpose=ci --label "JOB_NAME=$JOB_NAME" ' +
                                                                        "--label \"absoluteUrl=${currentBuild.absoluteUrl}\" " +
                                                                        "--label \"BUILD_NUMBER=${currentBuild.number}\" " +
                                                                        '--mount source=python-tmp-uiucpreson-imagevalidate,target=/tmp -e UV_CACHE_DIR=/tmp/uvcache ' +
                                                                        '--tmpfs /tmp_venv:exec -e UV_PROJECT_ENVIRONMENT=/tmp_venv ' +
                                                                        '--tmpfs /tmp_toxworkingdir:exec -e TOX_WORK_DIR=/tmp_toxworkingdir '
                                                                    ){
                                                                        withEnv(["UV_CONFIG_FILE=${createUnixUvConfig()}"]){
                                                                            try{
                                                                                sh(label: 'Running Tox',
                                                                                   script: "uv run --frozen --only-group=tox-uv tox run -e ${toxEnv} --runner uv-venv-lock-runner -vv"
                                                                                )
                                                                            } catch(e) {
                                                                                sh(script: 'uv python list')
                                                                                throw e
                                                                            }
                                                                        }
                                                                    }
                                                                }
                                                            } finally {
                                                                sh "${tool(name: 'Default', type: 'git')} clean -dfx"
                                                                sh "docker rmi ${image.id}"
                                                            }
                                                        }
                                                    }
                                                }
                                            ]
                                        }
                                    )
                                }
                            }
                        }
                        stage('Windows'){
                             when{
                                 expression {return nodesByLabel('windows && docker && x86').size() > 0}
                             }
                             environment{
                                 PIP_CACHE_DIR='C:\\Users\\ContainerAdministrator\\Documents\\pipcache'
                                 UV_TOOL_DIR='C:\\Users\\ContainerAdministrator\\Documents\\uvtools'
                                 UV_PYTHON_CACHE_DIR='C:\\Users\\ContainerAdministrator\\Documents\\uvpython'
                                 UV_CACHE_DIR='C:\\Users\\ContainerAdministrator\\Documents\\uvcache'
                             }
                             steps{
                                 script{
                                     def envs = []
                                     node('docker && windows'){
                                         try{
                                             checkout scm
                                             timeout(10){
                                                 docker.image(env.DEFAULT_PYTHON_DOCKER_IMAGE ? env.DEFAULT_PYTHON_DOCKER_IMAGE: 'python').inside(
                                                    '--label=purpose=ci --label "JOB_NAME=$JOB_NAME" ' +
                                                    "--label \"absoluteUrl=${currentBuild.absoluteUrl}\" " +
                                                    "--label \"BUILD_NUMBER=${currentBuild.number}\" " +
                                                    "--mount source=${SHARED_PIP_CACHE_VOLUME_NAME},target=${env:PIP_CACHE_DIR} "+
                                                    "--mount source=uv_python_cache_dir,target=${env.UV_PYTHON_CACHE_DIR}"
                                                ){
                                                     withEnv(["UV_CONFIG_FILE=${createWindowUVConfig()}",]){
                                                         bat(script: 'python -m venv venv && venv\\Scripts\\pip install --disable-pip-version-check uv')
                                                         retry(3){
                                                             envs = bat(
                                                                 label: 'Get tox environments',
                                                                 script: '@.\\venv\\Scripts\\uv run --frozen --quiet --only-group=tox tox list -d --no-desc',
                                                                 returnStdout: true,
                                                             ).trim().split('\r\n')
                                                         }
                                                     }
                                                }
                                            }
                                         } finally{
                                             bat "${tool(name: 'Default', type: 'git')} clean -dfx"
                                         }
                                     }
                                     parallel(
                                         envs.collectEntries{toxEnv ->
                                             def version = toxEnv.replaceAll(/py(\d)(\d+)/, '$1.$2')
                                             [
                                                 "Tox Environment: ${toxEnv}",
                                                 {
                                                    retry(3){
                                                         node('docker && windows'){
                                                            def image
                                                            checkout scm
                                                            timeout(time: 4, unit: 'HOURS') {
                                                                lock("${env.JOB_NAME} - ${env.NODE_NAME}"){
                                                                    image = docker.build(UUID.randomUUID().toString(), '-f scripts/resources/windows/Dockerfile --label=purpose=ci --build-arg PIP_DOWNLOAD_CACHE=c:/users/ContainerAdministrator/appdata/local/pip --build-arg UV_INDEX_URL --build-arg UV_EXTRA_INDEX_URL --build-arg UV_CACHE_DIR=c:/users/ContainerAdministrator/appdata/local/uv' + (env.DEFAULT_DOCKER_DOTNET_SDK_BASE_IMAGE ? " --build-arg CONAN_CENTER_PROXY_V2_URL --build-arg FROM_IMAGE=${env.DEFAULT_DOCKER_DOTNET_SDK_BASE_IMAGE} ": ' ') + '.')
                                                                }
                                                            }
                                                            try{
                                                                checkout scm
                                                                try{
                                                                    timeout(30){
                                                                        image.inside(
                                                                            '--label=purpose=ci --label "JOB_NAME=$JOB_NAME" ' +
                                                                            "--label \"absoluteUrl=${currentBuild.absoluteUrl}\" " +
                                                                            "--label \"BUILD_NUMBER=${currentBuild.number}\" " +
                                                                            "--mount source=${SHARED_PIP_CACHE_VOLUME_NAME},target=${env:PIP_CACHE_DIR} " +
                                                                            '--mount type=volume,source=uv_cache_dir,target=$UV_CACHE_DIR ' +
                                                                            "--mount source=uv_python_cache_dir,target=${env.UV_PYTHON_CACHE_DIR}"
                                                                        ){
                                                                            withEnv(["UV_CONFIG_FILE=${createWindowUVConfig()}",]){
                                                                                bat(label: 'Running Tox',
                                                                                    script: """uv python install cpython-${version}
                                                                                               uv run --frozen --only-group=tox-uv tox run --recreate -e ${toxEnv} --runner uv-venv-lock-runner -vvv
                                                                                            """
                                                                                )
                                                                            }
                                                                        }
                                                                    }
                                                                } finally{
                                                                     bat "${tool(name: 'Default', type: 'git')} clean -dfx"
                                                                }
                                                            } finally {
                                                                bat "docker rmi --no-prune ${image.id}"
                                                            }
                                                        }
                                                     }
                                                 }
                                             ]
                                         }
                                     )
                                 }
                             }
                         }
                    }
                }
            }
        }
        stage('Python Packaging'){
            when{
                equals expected: true, actual: params.BUILD_PACKAGES
            }
            failFast true
            parallel{
                stage('Platform Wheels: Mac'){
                    when {
                        anyOf {
                            equals expected: true, actual: params.INCLUDE_MACOS_X86_64
                            equals expected: true, actual: params.INCLUDE_MACOS_ARM
                        }
                    }
                    steps{
                        mac_wheels(config['supporting']['pythonVersions']['macOS'], params.TEST_PACKAGES, params, wheelStashes)
                    }
                }
                stage('Platform Wheels: Windows'){
                    when {
                        equals expected: true, actual: params.INCLUDE_WINDOWS_X86_64
                    }
                    steps{
                        windows_wheels(config['supporting']['pythonVersions']['windows'], params.TEST_PACKAGES, params, wheelStashes, SHARED_PIP_CACHE_VOLUME_NAME)
                    }
                }
                stage('Platform Wheels: Linux'){
                    when {
                        anyOf {
                            equals expected: true, actual: params.INCLUDE_LINUX_X86_64
                            equals expected: true, actual: params.INCLUDE_LINUX_ARM
                        }
                    }
                    steps{
                        linux_wheels(config['supporting']['pythonVersions']['linux'], params.TEST_PACKAGES, params, wheelStashes, SHARED_PIP_CACHE_VOLUME_NAME)
                    }
                }
                stage('Source Distribution Package'){
                    stages{
                        stage('Build sdist'){
                            agent {
                                docker{
                                    image 'ghcr.io/astral-sh/uv:debian'
                                    label 'linux && docker'
                                    args '--label=purpose=ci --label \"absoluteUrl=${currentBuild.absoluteUrl}\" --label \"JOB_NAME=${env.JOB_NAME}\" --label \"BUILD_NUMBER=${currentBuild.number}\" --mount source=python-tmp-uiucpreson-imagevalidate,target=/tmp'
                                  }
                            }
                            environment{
                                PIP_CACHE_DIR='/tmp/pipcache'
                                UV_CACHE_DIR='/tmp/uvcache'
                                UV_CONFIG_FILE=createUnixUvConfig()
                            }
                            steps{
                                script{
                                    try{
                                        sh(
                                            label: 'Package',
                                            script: 'uv build --sdist'
                                        )
                                        stash includes: 'dist/*.tar.gz,dist/*.zip', name: 'python sdist'
                                        archiveArtifacts artifacts: 'dist/*.tar.gz,dist/*.zip'
                                        wheelStashes << 'python sdist'
                                    } finally {
                                        sh "${tool(name: 'Default', type: 'git')} clean -dfx"
                                    }
                                }
                            }
                        }
                        stage('Test sdist'){
                            when{
                                equals expected: true, actual: params.TEST_PACKAGES
                            }
                            steps{
                                script{
                                    def testSdistStages = [failFast: true]
                                    testSdistStages << getMacSdistStages(params, config['supporting']['pythonVersions']['macOS'])
                                    testSdistStages << getWindowsSdistStages(params, config['supporting']['pythonVersions']['windows'])
                                    testSdistStages << getLinuxSdistStages(params, config['supporting']['pythonVersions']['linux'])
                                    parallel(testSdistStages)
                                }
                            }
                        }
                    }
                }
            }
        }
        stage('Release') {
            parallel {
                stage('Deploy to pypi') {
                    environment{
                        PIP_CACHE_DIR='/tmp/pipcache'
                        UV_TOOL_DIR='/tmp/uvtools'
                        UV_PYTHON_CACHE_DIR='/tmp/uvpython'
                        UV_CACHE_DIR='/tmp/uvcache'
                    }
                    agent {
                        docker{
                            image 'ghcr.io/astral-sh/uv:debian'
                            label 'docker && linux'
                            args "--label=purpose=ci --label \"absoluteUrl=${currentBuild.absoluteUrl}\" --label \"JOB_NAME=${env.JOB_NAME}\" --label \"BUILD_NUMBER=${currentBuild.number}\" --mount source=python-tmp-uiucpreson-imagevalidate,target=/tmp"
                        }
                    }
                    when{
                        allOf{
                            equals expected: true, actual: params.DEPLOY_PYPI
                            equals expected: true, actual: params.BUILD_PACKAGES
                        }
                        beforeAgent true
                        beforeInput true
                    }
                    options{
                        retry(3)
                    }
                    input {
                        message 'Upload to pypi server?'
                        parameters {
                            choice(
                                choices: getPypiConfig(),
                                description: 'Url to the pypi index to upload python packages.',
                                name: 'SERVER_URL'
                            )
                        }
                    }
                    steps{
                        script{
                            wheelStashes.each{
                                unstash it
                            }
                        }
                        withEnv(
                            [
                                "TWINE_REPOSITORY_URL=${SERVER_URL}",
                            ]
                        ){
                            withCredentials(
                                [
                                    usernamePassword(
                                        credentialsId: 'jenkins-nexus',
                                        passwordVariable: 'TWINE_PASSWORD',
                                        usernameVariable: 'TWINE_USERNAME'
                                    )
                                ]){
                                    sh(
                                        label: 'Uploading to pypi',
                                        script: 'uv run --only-group release twine upload --disable-progress-bar --non-interactive dist/*'
                                    )
                            }
                        }
                    }
                    post{
                        cleanup{
                            cleanWs(
                                deleteDirs: true,
                                patterns: [
                                        [pattern: 'dist/', type: 'INCLUDE'],
                                        [pattern: '**/__pycache__/', type: 'INCLUDE'],
                                    ]
                            )
                        }
                    }
                }
                stage('Deploy Online Documentation') {
                    when{
                        equals expected: true, actual: params.DEPLOY_DOCS
                        beforeAgent true
                        beforeInput true
                    }

                    agent {
                        dockerfile {
                            filename 'ci/docker/linux/jenkins/Dockerfile'
                            label 'linux && docker'
                            additionalBuildArgs '--build-arg PIP_EXTRA_INDEX_URL --build-arg CONAN_CENTER_PROXY_V2_URL'
                            args "--label=purpose=ci --label \"absoluteUrl=${currentBuild.absoluteUrl}\" --label \"JOB_NAME=${env.JOB_NAME}\" --label \"BUILD_NUMBER=${currentBuild.number}\""
                        }
                    }
                    options{
                        timeout(time: 1, unit: 'DAYS')
                    }
                    input {
                        message 'Update project documentation?'
                    }
                    steps{
                        unstash 'DOCS_ARCHIVE'
                        withCredentials([usernamePassword(credentialsId: 'dccdocs-server', passwordVariable: 'docsPassword', usernameVariable: 'docsUsername')]) {
                            sh 'python utils/upload_docs.py --username=$docsUsername --password=$docsPassword --subroute=imagevalidate build/docs/html apache-ns.library.illinois.edu'
                        }
                    }
                    post{
                        cleanup{
                            cleanWs(
                                    deleteDirs: true,
                                    patterns: [
                                        [pattern: 'build/', type: 'INCLUDE'],
                                        [pattern: 'dist/', type: 'INCLUDE'],
                                        ]
                                )
                        }
                    }
                }
            }
        }
    }
}
