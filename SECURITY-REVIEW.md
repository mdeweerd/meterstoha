# Security review

| Severity | File                              | Finding                                                                                      | Resolution                                                                                                               |
| -------- | --------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Medium   | `addon_meterstoha/Dockerfile:1,4` | The default base-image tag was mutable, so builds could resolve to different image contents. | Pinned the default image to its verified SHA-256 manifest digest. Dependabot already updates Docker dependencies weekly. |
