# Roles and privileged access

| Who                    | Provileges |
| ---------------------- | ---------- |
| Anyone with a pulse    | Can view and clone our repositories |
| Generic GitHub user    | Can fork to own org/account, open issues, and make pull requests |
| People on GEOS-ESM org | Can push to non-protected branches on GEOS-ESM org |
| GMAO gatekeepers       | Can approve pull requests onto *protected* branches |
| GEOS-ESM org admins    | Can walk on water :-) |

> [!NOTE]
> People on GEOS-ESM org: GMAO staff and pre-approved outside collaborators

# Branches

## Branch categories, naming etc.

| Branch  | Category  | Security       | Longevity | Naming Convention                 | Purpose |
| --      | --        | --             | --        | --                                | --      |
| main    | `main`    | Protected      | Permanent | `main`                            | This is where release tags are issued from |
| develop | `develop` | Protected      | Permanent | `develop`                         | This is where candidate releases are accumulated |
| system  | `develop` | Protected      | Permanent | See [Ops branches](#ops-branches) | |
| feature | `feature` | Unprotected    | Transient | `feature/[<repo>/]#<num>-<descr>` | Used to develop specific enhancement features |
| bugfix  | `feature` | Unprotected    | Transient | `bugfix/[<repo>/]#<num>-<descr>`  | Used for implementing bug fixes |
| hotfix  | `feature` | Unprotected    | Transient | `hotfix/[<repo>/]#<num>-<descr>`  | Used for hot fixes, a special form of bug fixes applicable to older releases currently used in production |

> [!NOTE]  
> `<repo>` - Repository name (optional). This is only needed, to anchor issue number, when creating companion branches in other repositories  
> `<num>` - issue number (the leading '#' is required)  
> `<descr>` - description

> [!NOTE]  
> Feature branches are deleted once a pull request is merged into develop

### Best practices for *feature* branches
- Keep it focused on a single issue (ideal) or at least on a few features to promote continuous integration
- Delete once a pull request has been merged

## Special case - fork of an external repository

- For these repositories, we should maintain consistency of `main` and `develop` with the external org's repository
- For internal use, we use `geos/main` and `geos/develop` instead
- Feature/bugfix branches can use usual names

# Tags

## Tag naming

| Tag               | Naming convention | Purpose |
| ----------------- | ----------------- | -- |
| Release           | `vM.m.p`          | A formal release of a package following [semantic versioning](#using-semantic-versioning). Typically on branch `main` |
| Release candidate | `vM.m.p-rc.#`     | An optional tag used for testing before `vM.m.p` <br> Typically on `main` as well |
| Alpha/Beta        | `vM.m.p-alpha.#` <br> `vM.m.p-beta.#` | Alpha is a very early version of a release tag <br> Beta tags are somewhat more mature, but not at the stage of release candidates |
| Hotfixes          | `vM.m.p` <br> `vM.m.p+hotfix.#` | Preferred form <br> Alternate form, when `p+1` exists |
| Experimental      | `<feature>/xM.m.p` | `<feature>` - name of the feature branch <br> When working on feature branches, an experimental tag may be necessary before running long experiments <br> **Should be deleted** when corresponding feature branch is deleted |
| System            | See [Ops tags](#ops-tags) | |

> [!NOTE]  
> The `components.yaml` of tagged fixtures should **never** point to branches

# Ops branches and tags

## Ops branches
These are **protected** branches that are **permanent**, and are used to collect operations specific changes. These are meant to replace the following old style CVS tags, 
| Old style CVS tag | Git branch |
| --                | --         |
| GEOS-FP           | `system/GEOS-FP/develop` |
| GEOS-IT           | `system/GEOS-IT/develop` |
| M21C              | `system/M21C/develop` |

## Ops tags
These are meant to replace the following old style CVS tags
| Old style CVS tag          | Git release tag |
| --                         | --         |
| `GEOSadas-5.30.3`          | `v5.30.3` (fixture) <br> `system/GEOS-FP/v5.30.3` (product) |
| `rt-GEOSadas-5.30.3-x0047` | `system/GEOS-FP/x0047` |
| `M21C_adas-5.30.1`         | `system/M21C/v5.30.1` |

# Appendix

## Using semantic versioning

https://semver.org/

### Major/minor/patch

![semver-1](https://github.com/user-attachments/assets/888fe96c-34e1-46e6-8a2d-e03cd96cce4c)

> [!NOTE]  
> Actual **Release Tags** should start with a "v". For example, `v2.7.0` is semantic version `2.7.0`

> [!NOTE]  
> 3.2.11 > 3.2.10  
> 3.2.11 > 3.1.25  
> 3.2.11 > 2.17.188

### Pre-release label

![semver-2](https://github.com/user-attachments/assets/dd5e8054-712c-4159-8e6a-34a68f47af0a)

> [!CAUTION]  
> 3.2.11-beta < 3.2.11

> [!CAUTION]
> A prerelease version indicates that the version is unstable and might not satisfy the intended compatibility requirements as denoted by its associated normal version.

### Hot fixes

![semver-3](https://github.com/user-attachments/assets/d3c82ca8-e504-410e-b8c7-fc90892e74de)

> [!CAUTION]
> A hotfix may interfere with tag sequencing: 3.2.11+hotfix.1 > 3.2.12, as 3.2.12 may not include the hotfix