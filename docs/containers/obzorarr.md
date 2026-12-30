---
hide:
  - toc
title: edbfi/obzorarr
---

[:octicons-mark-github-16: GitHub](https://github.com/edbfi/obzorarr-docker){ class="header-links" target="_blank" rel="noopener" }
[:octicons-container-16: ghcr.io](https://github.com/users/edbfi/packages/container/package/obzorarr-docker){ class="header-links" target="_blank" rel="noopener" }

[:octicons-link-16: Source Code](https://github.com/edbfi/obzorarr){ class="header-links" target="_blank" rel="noopener" }

<div class="image-logo"><img src="/img/image-logos/obzorarr.svg" alt="logo"></div>

!!! question "What is this?"

    Obzorarr is a "Plex Wrapped" application that syncs viewing history from your Plex Media Server and generates yearly statistics with an animated slideshow presentation - similar to Spotify Wrapped. It doesn't require Tautulli; it only relies on the Plex API.

!!! note "Branches and Tags"

    **`:nightly`** is available for amd64 and arm64. It is built from a reviewed, pinned application revision and published after native runtime checks.

    Stable version **0.1.11** is preserved. The `release`, `latest` and `pr` image tags are not yet published in this namespace.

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
<tr><td><div id="tag30767" onclick="CopyToClipboard('tag30767');return false;" class="tag-decoration">nightly</div><div id="tag8829" onclick="CopyToClipboard('tag8829');return false;" class="tag-decoration">nightly-3f51699</div><div id="tag7629" onclick="CopyToClipboard('tag7629');return false;" class="tag-decoration">nightly-2c77c2817cf2d63b76107d1b09369ce7e5e8e99c</div></td><td>Pinned nightly snapshot</td><td><a href="https://github.com/edbfi/obzorarr-docker/commit/3f51699d85db1e84e72c6a4d987d11e69295e454" target="_blank">refactor: migrate nightly packaging and validated publication (#7)</a></td><td><a href="https://github.com/edbfi/obzorarr-docker/actions/runs/34630805189" target="_blank">2026-09-11 18:02:38</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag17879" onclick="CopyToClipboard('tag17879');return false;" class="tag-decoration">release</div><div id="tag619" onclick="CopyToClipboard('tag619');return false;" class="tag-decoration">release-16199a9</div><div id="tag23362" onclick="CopyToClipboard('tag23362');return false;" class="tag-decoration">release-0.1.11</div><div id="tag20295" onclick="CopyToClipboard('tag20295');return false;" class="tag-decoration">release-v0</div><div id="tag21837" onclick="CopyToClipboard('tag21837');return false;" class="tag-decoration">release-v0.1</div><div id="tag18812" onclick="CopyToClipboard('tag18812');return false;" class="tag-decoration">release-v0.1.11</div></td><td>Releases</td><td><a href="https://github.com/edbfi/obzorarr-docker/commit/16199a9c6ad34fb0da8cf718e1911223a6becfac" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/edbfi/obzorarr-docker/actions/runs/52663938791" target="_blank">2026-12-30 02:34:37</a></td></tr>
</tbody>
  </table>
</div>

!!! note "Persistent configuration"

    Keep your `/config` volume when replacing the container. Back it up before upgrading; it contains the application database and settings.

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name obzorarr \
        -p 3000:3000 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        ghcr.io/edbfi/obzorarr-docker:nightly
    ```

=== "compose"

    ```yaml linenums="1"
    services:
      obzorarr:
        container_name: obzorarr
        image: ghcr.io/edbfi/obzorarr-docker:nightly
        ports:
          - "3000:3000"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
        volumes:
          - /<host_folder_config>:/config
    ```

--8<-- "includes/wireguard.md"
