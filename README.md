# Last Updated.2025-10-01
________________________

# 최초 구성 시 체크리스트!!
- [ ] EDU-EKS-ARGO-JENKINS 소스코드 테라폼으로 생성된 AWS자원 명 확인 필요 (참고-nlee로 검색)
- [ ] Jenkins Master 이미지 Repository 설정
- [ ] Jenkins Url 설정
```yaml
# value.yaml
jenkins:
  controller:
    image: 
      registry: "NAME_YOUR_REGISTRY"        # 527449218003.dkr.ecr.ap-northeast-2.amazonaws.com
      repository: "NAME_YOUR_REPOSITORY"    # awsdc-ecr-com-shr-jenkinsagile
      tag: "TAG"                            # jdk21
    jenkinsUrl: "URL_YOUR_JENKINS"          # jenkinsagile.koreanair.com
    jenkinsUriPrefix: "/jenkins"            # "" 또는 "/jenkins"
```
- [ ] Credentials 업데이트
토큰 발급은 가이드 문서 참고
<span style="color:rgb(233, 128, 0)">password 및 username 업데이트 </span>
```yaml
# ALM Tools 사용을 위한 기본 Credentials 정보 업데이트
jenkins:
  controller:
    JCasC:
      configScripts:
        credentials-config: |
          credentials:
            system:
              domainCredentials:
              - credentials:
                - usernamePassword:
                    id: "ifuser-bitbucket"
                    password: "${json:bitbucketToken:${arn:aws:secretsmanager:ap-northeast-2:593793028939:secret:bdp/shr/eks/jenkins/passwords-0WgrL6}}"
                    username: "${json:username:${arn:aws:secretsmanager:ap-northeast-2:593793028939:secret:bdp/shr/eks/jenkins/passwords-0WgrL6}}"
                    scope: GLOBAL
                    usernameSecret: true
                    description: "bitbucket 계정 및 토큰"
```
- [ ] Ingress 설정
<span style="color:rgb(233, 128, 0)">hostname 및 - path 업데이트 </span>
```yaml
jenkins:
  controller:
    ingress:
      enabled: true
      ingressClassName: nginx
      hostName: jenkinsagile.koreanair.com
      paths:
        - path: /jenkins
          pathType: Prefix
          backend:
            service:
              name: jenkins
              port:
                number: 7080                  # 포트를 변경할 경우, Jenkins Service Port도 변경해야 합니다.
```
- [ ] ServiceAccout role-arn 설정
```yaml
jenkins:
  serviceAccount:
    annotations:
      eks.amazonaws.com/role-arn: "NAME_YOUR_ROLE"      # arn:aws:iam::593793028939:role/com-shr-role-eks-jenkins-main
 
  serviceAccountAgent:
    annotations:
      eks.amazonaws.com/role-arn: "NAME_YOUR_ROLE"      # arn:aws:iam::593793028939:role/com-shr-role-eks-jenkins-worker
```

________________________
# Chart.yaml

| Key | Type | Description |
|:----|:-----|:---------|:------------|
| [version](./Chart.yaml#L6) | string | Jenkins Master Version. |

------------------------------------------------------------

# values.yaml
values.yaml 파일에 대한 전체구조는 [헬름 차트](https://github.com/jenkinsci/helm-charts/blob/main/charts/jenkins/values.yaml)를 참고하시기 바랍니다.


# Okta 설정 참고
```bash
jenkins.controller.JCasC:
  securityRealm: |-
    # oic:
    #   allowedTokenExpirationClockSkewSeconds: 0
    #   authorizationServerUrl: "https://login.koreanair.com/oauth2/v1/authorize"
    #   automanualconfigure: "auto"
    #   clientId: "0oahl74cqutAhe4IC697"
    #   clientSecret: "{AQAAABAAAABQTS2h2MuMJ/UGF4widzcTHFSzqxpswikWbSGs4lRbWJHpodM5b0GGOQG6IvrVzofjuGHibvE+zYB+Q0QuDFOQTow9RN+zkMIxnNiVKJQ+xGu3AylyGLzjy99ZFEPqaMsW}"
    #   disableSslVerification: false
    #   emailFieldName: "email"
    #   endSessionEndpoint: "https://login.koreanair.com/oauth2/v1/logout"
    #   escapeHatchSecret: "{AQAAABAAAABAgj+8zXftzGxTrmgcoMQzn0SDWUVP1nFOFpr3lFjAv0wqvoiZOXeCu/KF/6eDL8sz6sipSn/Lc2iXRpp8NAYtP/tYfbLnosmV9UuNyHGWERQ=}"
    #   groupsFieldName: "groups"
    #   jwksServerUrl: "https://login.koreanair.com/oauth2/v1/keys"
    #   logoutFromOpenidProvider: false
    #   scopes: "address phone openid profile offline_access groups email"
    #   tokenAuthMethod: "client_secret_post"
    #   tokenServerUrl: "https://login.koreanair.com/oauth2/v1/token"
    #   useRefreshTokens: true
    #   userInfoServerUrl: "https://login.koreanair.com/oauth2/v1/userinfo"
    #   userNameField: "name"
    #   wellKnownOpenIDConfigurationUrl: "https://login.koreanair.com/.well-known/openid-configuration"

```

# Global 변수 설정 참고
```bash
jenkins.controller.JCasC:
  configScripts:
    general-settings: |
      jenkins:
        globalNodeProperties:
        - envVars:
          env:
            - key: "NAME_YOUR_KEY"
              value: "NAME_YOUR_VALUE"

```