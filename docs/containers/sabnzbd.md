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
<tr><td><div id="tag26301" onclick="CopyToClipboard('tag26301');return false;" class="tag-decoration">nightly</div><div id="tag28396" onclick="CopyToClipboard('tag28396');return false;" class="tag-decoration">nightly-a955711</div><div id="tag13598" onclick="CopyToClipboard('tag13598');return false;" class="tag-decoration">nightly-85d4db0900666bf16dc15f2f399cb88640199181</div></td><td>Every commit to develop</td><td><a href="https://github.com/edbfi/sabnzbd/commit/a955711df04d0b8b71327d504e14de9da52161a4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/edbfi/sabnzbd/actions/runs/52715982653" target="_blank">2026-12-30 08:54:47</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag27948" onclick="CopyToClipboard('tag27948');return false;" class="tag-decoration">release</div><div id="tag1575" onclick="CopyToClipboard('tag1575');return false;" class="tag-decoration">release-24e4cac</div><div id="tag16986" onclick="CopyToClipboard('tag16986');return false;" class="tag-decoration">release-5.2.0</div><div id="tag9250" onclick="CopyToClipboard('tag9250');return false;" class="tag-decoration">release-v5</div><div id="tag26931" onclick="CopyToClipboard('tag26931');return false;" class="tag-decoration">release-v5.2</div><div id="tag843" onclick="CopyToClipboard('tag843');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/edbfi/sabnzbd/commit/24e4cac1e84fa080778b3a77ed38d69442de71da" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/edbfi/sabnzbd/actions/runs/52715995489" target="_blank">2026-12-30 08:54:52</a></td></tr>
<tr><td><div id="tag20215" onclick="CopyToClipboard('tag20215');return false;" class="tag-decoration">testing</div><div id="tag6483" onclick="CopyToClipboard('tag6483');return false;" class="tag-decoration">testing-9f17b65</div><div id="tag27007" onclick="CopyToClipboard('tag27007');return false;" class="tag-decoration">testing-5.2.1RC2</div></td><td>Pre-releases</td><td><a href="https://github.com/edbfi/sabnzbd/commit/9f17b657bf62a6b79a9a0de2e1866d6db1cec20f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/edbfi/sabnzbd/actions/runs/52715994184" target="_blank">2026-12-30 08:54:52</a></td></tr>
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
