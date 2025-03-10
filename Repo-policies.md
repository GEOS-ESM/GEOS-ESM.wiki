# Branches

## Branch Types

| Branch Type | Security Level | Longevity | Purpose |
| -- | -- | -- | -- |
| main | Protected | Permanent | This is where release tags are issued from |
| develop | Protected | Permanent | This is where candidate releases are accumulated |
| feature | Unprotected | Transient | Feature branches are deleted once a pull request is merged into develop |

> [!NOTE]  
> First line of a pull request should be `Fixes #num`. This enables issue `#num` to be automatically closed.

## Branch Naming

| Branch | Naming Convention | Purpose |
| -- | -- | -- |
| main | main | Used to be called *master* in early docs |
| develop | develop | As the name suggests |
| feature | feature/[$repo/]$num-$descr[^1] | Used to develop specific enhancement features |
| bugfix | bugfix/[$repo/]$num-$descr[^1] | Used for implementing bug fixes |
| hotfix | hotfix/[$repo/]$num-$descr[^1] | Used for hot fixes, a special form of bug fixes applicable to older releases currently used in production |

[^1]: $repo - Repository name (optional). Used to anchor issue number. This is only needed when creating companion branches in other repositories.
  $num - issue number
  $descr - description

### Best practices for *feature* branches


