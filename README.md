# packages-repo
Pre-compiled packages compatible with OpenMANET

## Publishing to S3

Each push to `main`, including merges and firmware release pushes, uploads
the 24.10 feed to `s3://openmanet/packages/24.10/` in `us-east-1`.
The workflow preserves the `packages/` and `targets/` trees and uploads
package files before repository indexes. It overwrites matching keys and
leaves older objects in place.

GitHub Actions uses OIDC to assume `OpenMANETPackagePublisher`. The role
trusts `repo:OpenMANET/packages-repo:ref:refs/heads/main` with audience
`sts.amazonaws.com` and allows only `s3:PutObject` under the feed prefix.
No AWS secrets are required in GitHub. To publish a new feed version,
update both the workflow paths and the role's `UploadPackageFeed` policy.
