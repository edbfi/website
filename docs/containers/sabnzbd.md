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
<tr><td><div id="tag3012" onclick="CopyToClipboard('tag3012');return false;" class="tag-decoration">nightly</div><div id="tag26540" onclick="CopyToClipboard('tag26540');return false;" class="tag-decoration">nightly-090b147</div><div id="tag7014" onclick="CopyToClipboard('tag7014');return false;" class="tag-decoration">nightly-42e8aaca22d27afa5f722d2bc57916e93a824b7d</div></td><td>Every commit to develop</td><td><a href="https://github.com/edbfi/sabnzbd/commit/090b147eb09310b6f8b1aa2e87c02edc51e1b782" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/edbfi/sabnzbd/actions/runs/52795049789" target="_blank">2026-12-30 16:46:23</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag5287" onclick="CopyToClipboard('tag5287');return false;" class="tag-decoration">release</div><div id="tag8451" onclick="CopyToClipboard('tag8451');return false;" class="tag-decoration">release-76f1f37</div><div id="tag22344" onclick="CopyToClipboard('tag22344');return false;" class="tag-decoration">release-5.2.1</div><div id="tag31881" onclick="CopyToClipboard('tag31881');return false;" class="tag-decoration">release-v5</div><div id="tag27074" onclick="CopyToClipboard('tag27074');return false;" class="tag-decoration">release-v5.2</div><div id="tag13820" onclick="CopyToClipboard('tag13820');return false;" class="tag-decoration">release-v5.2.1</div></td><td>Releases</td><td><a href="https://github.com/edbfi/sabnzbd/commit/76f1f37c402138b8e55178bd721466d0f2622228" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/edbfi/sabnzbd/actions/runs/52795053486" target="_blank">2026-12-30 16:46:24</a></td></tr>
<tr><td><div id="tag22880" onclick="CopyToClipboard('tag22880');return false;" class="tag-decoration">testing</div><div id="tag28511" onclick="CopyToClipboard('tag28511');return false;" class="tag-decoration">testing-f2feec2</div><div id="tag13591" onclick="CopyToClipboard('tag13591');return false;" class="tag-decoration">testing-5.2.1</div><div id="tag13253" onclick="CopyToClipboard('tag13253');return false;" class="tag-decoration">testing-v5</div><div id="tag11780" onclick="CopyToClipboard('tag11780');return false;" class="tag-decoration">testing-v5.2</div><div id="tag2273" onclick="CopyToClipboard('tag2273');return false;" class="tag-decoration">testing-v5.2.1</div></td><td>Pre-releases</td><td><a href="https://github.com/edbfi/sabnzbd/commit/f2feec2a1754d86625f77dec4ca732d254c75d44" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/edbfi/sabnzbd/actions/runs/52854700492" target="_blank">2026-12-30 22:38:32</a></td></tr>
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
