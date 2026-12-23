# The box resolves through public DNS, not the ISP's

HiNet's resolver, which DHCP hands the box, answers some hostnames with a
filtering block page instead of the real address. On 2026-12-23 that took IGDB
out for the media app: every autofill failed after about 45 seconds of retries,
while the same call worked from a laptop on a different resolver. The box now
ignores DHCP's DNS and uses `1.1.1.1` and `8.8.8.8` (`docs/shared-stack.md`,
"The box resolves through 1.1.1.1, not the ISP"). A resolver that answers
honestly matters more here than whatever the ISP's resolver adds.

Rejected:

- **DNS for Docker only** (`"dns"` in `/etc/docker/daemon.json`). It fixes the
  containers but leaves the host, `cloudflared` included, on the filtering
  resolver, and it changes the file that also carries the log-driver cap.
- **Reporting the false positive to HiNet and waiting.** Worth doing, but it
  fixes one hostname on HiNet's schedule, and the next blocked name fails the
  same way.
- **Editing `00-installer-config.yaml`.** A separate `90-dns.yaml` keeps the
  change visible as one file and survives a regenerated installer config.

**What reopens this:** public resolvers becoming unreachable from the home
network, or a need for local names that only the router's DNS serves.
