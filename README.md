# k8s

Argo CD 가 동기화하는 매니페스트 저장소. Azure(AKS, site: azure)와 AWS(EKS, site: aws) 의 Argo CD 가 각자 자기 경로를 본다. 두 클러스터 모두 한국(Azure 한국 중부, AWS 서울)에 있어 사이트는 클라우드 이름으로 구분한다.

## 1. 구조

```text
k8s/
├── .github/
│   ├── CODEOWNERS
│   └── workflows/
│       ├── branch-guard.yml          main PR 은 dev 에서만
│       └── k8s.check.yml             kustomize build + kubeconform
├── argocd/                           Application 정의 (root Application 이 동기화)
│   ├── azure/                        AKS 의 root 가 보는 경로
│   └── aws/                          EKS 의 root 가 보는 경로
├── addon/                            클러스터 add-on (External Secrets, Prometheus · Grafana 등)
└── apps/
    └── petclinic/
        ├── base/                     web · was 공통 매니페스트
        └── overlays/
            ├── azure-prod/           ns prod-petclinic · ACR 이미지
            ├── azure-dev/            ns dev-petclinic  · ACR 이미지
            └── aws-prod/             ns prod           · ECR 이미지
```

root Application 은 infra `bootstrap-argocd/{azure,aws}` 가 Terraform 으로 한 번만 설치한다. 그 뒤 Application · add-on 추가는 모두 이 저장소의 Git 변경으로 한다.

## 2. 파이프라인

```text
feat/<작업> ──push──▶ dev ──PR──▶ main ──▶ Argo CD (azure · aws) 가 main 동기화
   k8s check          k8s check   k8s check
                      ▲           + 팀장 승인
                      │
      app 저장소 bump-k8s 가 이미지 태그 커밋
```

| 이벤트 | 하는 일 |
|---|---|
| `feat/**` · `dev` push, PR(→dev, →main) | `kustomize build` · `kubeconform` 스키마 검사 |
| main 병합 | (워크플로 없음) Argo CD 가 자동 동기화 |

- push 방식 CD 가 없으므로 CI 에 클러스터 자격 증명이 없다.
- 예외: `dev-petclinic`(Application `petclinic-dev`)은 **dev** 브랜치를 따라간다. dev 에 들어온 변경은 main 승인 전에 dev 네임스페이스에서 먼저 확인한다.
- app 저장소가 main 에 병합되면 `bump-k8s` 가 overlay 의 `images[].newTag` 를 바꿔 **dev** 에 커밋한다. 배포는 이 저장소의 dev → main PR 이 승인되어야 일어난다.

## 3. GitHub 설정

- Ruleset 은 infra 와 같다. main 의 필수 체크는 `branch guard / dev-only`, `k8s check / validate` 이다.
- app 저장소의 bump-k8s 가 쓰는 GitHub App 을 이 저장소에 설치한다(Contents: Read and write). dev 브랜치 ruleset 이 push 를 막으면 이 App 을 bypass 에 추가한다.
