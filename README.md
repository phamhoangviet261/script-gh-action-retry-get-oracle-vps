# OCI Free VM Retry Script

Auto-retry tạo Oracle Cloud Always Free VM (ARM A1.Flex / x86 Micro) qua GitHub Actions.

## Setup

### GitHub Secrets cần set (Settings → Secrets and variables → Actions):

| Secret | Giá trị |
|--------|---------|
| `OCI_USER` | `ocid1.user.oc1..aaaaaaaarbdkqpxzgsxjolen756x6dt5itu7bx7va2eiuzzb22vxv6eojbpa` |
| `OCI_FINGERPRINT` | `cf:d1:5c:ed:c5:ba:ac:14:e6:f7:c8:69:91:c7:9b:12` |
| `OCI_TENANCY` | `ocid1.tenancy.oc1..aaaaaaaacwbuemkoassi2lfzcuonwqbybr4vhivaq7s7ikv7pjpzuq6yxrsq` |
| `OCI_REGION` | `ap-singapore-1` |
| `OCI_PRIVATE_KEY` | Nội dung file `.pem` (private key) |
| `OCI_SSH_PUBLIC_KEY` | Nội dung file SSH public key (`~/.ssh/id_rsa.pub`) |

### Chạy

Actions tab → "OCI ARM Retry" → Run workflow

Script sẽ tự retry cho đến khi tạo được VM, tự chain job liên tục.

## Credit

Based on [WendyChen330/oci-arm-retry](https://github.com/WendyChen330/oci-arm-retry)
