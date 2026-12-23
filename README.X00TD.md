# X00TD kernel integration

This fork follows the official Baka-SU/BakaSU main branch. Its initial
upstream base is ed005f8dd0eef218ec2b8b7f06a22004797a9c09.

The downstream changes support faultable init-string reads from manual
hooks, credential-scoped daemon lookup, and Android scheduling of root
app processes. Each change is a separate commit. Manager authentication
and the existing seccomp behavior are retained.

Kernel setup clones Kyura-Ground/BakaSU. The cooking-kernel CircleCI
workflow records the exact source URL and revision used for each build.
