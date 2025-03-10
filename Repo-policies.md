# Branches

## Branch Types

| Branch Type | Security Level | Longevity | Purpose |
| -- | -- | -- | -- |
| main | Protected | Permanent | This is where release tags are issued from |
| develop | Protected | Permanent | This is where candidate releases are accumulated |
| feature | Unprotected | Transient | Feature branches are deleted once a pull request is merged into develop |

> [!NOTE]  
> First line of a pull request should be `Fixes $num`. This enables issue `$num` to be automatically closed.

## Branch Naming

| Branch | Naming Convention | Purpose |
| -- | -- | -- |
| main | `main` | Used to be called *master* in early docs |
| develop | `develop` | As the name suggests |
| feature | `feature/[$repo/]$num-$descr` | Used to develop specific enhancement features |
| bugfix | `bugfix/[$repo/]$num-$descr` | Used for implementing bug fixes |
| hotfix | `hotfix/[$repo/]$num-$descr` | Used for hot fixes, a special form of bug fixes applicable to older releases currently used in production |

> [!NOTE]  
> `$repo` - Repository name (optional). Used to anchor issue number. This is only needed when creating companion branches in other repositories  
> `$num` - issue number  
> `$descr` - description

### Best practices for *feature* branches
- Keep it focused on a single issue (ideal) or at least on a few features to promote continuous integration
- Delete once a pull request has been merged

## Special case - fork of an external repository

- For these repositories, we should maintain consistency of `main` and `develop` with the external org's repository
- For internal use, we use `geos/main` and `geos/develop` instead
- Feature/bugfix branches can use usual names

# Tags

## Tag naming

| Tag | Naming convention | Purpose |
| -- | -- | -- |
| Release | `vM.m.p` | Follows [semantic versioning](#using-semantic-versioning). Typically on branch `main` |
| Release candidate | `vM.m.p-rc.#` | An optional tag used for testing before `vM.m.p` <br> Typically on `main` as well |
| Alpha/Beta | `vM.m.p-alpha.#` <br> `vM.m.p-beta.#` | Alpha is a very early version of a release tag <br> Beta tags are somewhat more mature, but not at the stage of release candidates |
| Hotfixes | `vM.m.p` <br> `vM.m.p+hotfix.#` (when `p+1` exists) | Always used for tagging hot fixes |
| Experimental | `$feature/xM.m.p` | `$feature` - name of the feature branch <br> When working on feature branches, an experimental tag may be necessary before running long experiments <br> **Should be deleted** when corresponding feature branch is deleted |

> [!NOTE]  
> The `components.yaml` of tagged fixtures should never point to branches

# Appendix

## Using semantic versioning

https://semver.org/

### Major/minor/patch

![semver-1](https://github.com/user-attachments/assets/888fe96c-34e1-46e6-8a2d-e03cd96cce4c)

> [!NOTE]  
> Actual **Release Tags** should start with a "v". For example, `v2.7.0` is semantic version `2.7.0`