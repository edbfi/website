---
hide:
  - toc
title: edbfi/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/edbfi/sabnzbd){ class="header-links" target="_blank" rel="noopener" }
[:octicons-container-16: ghcr.io](https://github.com/users/edbfi/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }

[:octicons-link-16: Upstream Project](https://sabnzbd.org){ class="header-links" target="_blank" rel="noopener" }

<div class="image-logo"><img src="/img/image-logos/sabnzbd.svg" alt="logo"></div>

!!! question "What is this?"

    This is a fork of Hotio's [SABnzbd](https://hotio.dev/containers/sabnzbd) Docker image, that includes ffprobe, at `/app/bin/ffprobe`. Useful for scripts.

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag12041" onclick="CopyToClipboard('tag12041');return false;" class="tag-decoration">nightly</div><div id="tag14468" onclick="CopyToClipboard('tag14468');return false;" class="tag-decoration">nightly-58c7ba7</div><div id="tag27902" onclick="CopyToClipboard('tag27902');return false;" class="tag-decoration">nightly-85409cb30d708bd3c68adab6423082f36d9d0a6f</div></td><td>Every commit to develop</td><td><a href="https://github.com/edbfi/sabnzbd/commit/58c7ba737b4ccb07393dd93766b6edf69260c4db" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/edbfi/sabnzbd/actions/runs/52854704821" target="_blank">2026-12-30 22:38:34</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag4449" onclick="CopyToClipboard('tag4449');return false;" class="tag-decoration">release</div><div id="tag15229" onclick="CopyToClipboard('tag15229');return false;" class="tag-decoration">release-c27c316</div><div id="tag8856" onclick="CopyToClipboard('tag8856');return false;" class="tag-decoration">release-5.2.1</div><div id="tag20358" onclick="CopyToClipboard('tag20358');return false;" class="tag-decoration">release-v5</div><div id="tag22325" onclick="CopyToClipboard('tag22325');return false;" class="tag-decoration">release-v5.2</div><div id="tag17552" onclick="CopyToClipboard('tag17552');return false;" class="tag-decoration">release-v5.2.1</div></td><td>Releases</td><td><a href="https://github.com/edbfi/sabnzbd/commit/c27c316c243855e52f58357d856b40f70e41e4ad" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/edbfi/sabnzbd/actions/runs/52854686365" target="_blank">2026-12-30 22:38:27</a></td></tr>
<tr><td><div id="tag27244" onclick="CopyToClipboard('tag27244');return false;" class="tag-decoration">testing</div><div id="tag3383" onclick="CopyToClipboard('tag3383');return false;" class="tag-decoration">testing-f2feec2</div><div id="tag9277" onclick="CopyToClipboard('tag9277');return false;" class="tag-decoration">testing-5.2.1</div><div id="tag10097" onclick="CopyToClipboard('tag10097');return false;" class="tag-decoration">testing-v5</div><div id="tag20705" onclick="CopyToClipboard('tag20705');return false;" class="tag-decoration">testing-v5.2</div><div id="tag14307" onclick="CopyToClipboard('tag14307');return false;" class="tag-decoration">testing-v5.2.1</div></td><td>Pre-releases</td><td><a href="https://github.com/edbfi/sabnzbd/commit/f2feec2a1754d86625f77dec4ca732d254c75d44" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/edbfi/sabnzbd/actions/runs/52854700492" target="_blank">2026-12-30 22:38:32</a></td></tr>
</tbody>
  </table>
</div>

The `release` (also `latest`), `testing` and `nightly` images are published for amd64 and arm64 after native validation and review. Testing currently contains the same 5.1.3 release; nightly is a pinned 5.2.0 development snapshot. Updates and publication are manual.

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name sabnzbd \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp,8080/udp" \
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/edbfi/sabnzbd
    ```

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/edbfi/sabnzbd
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp,8080/udp
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

--8<-- "includes/wireguard.md"
