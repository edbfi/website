---
hide:
  - toc
title: edbfi/qflood
---

[:octicons-mark-github-16: GitHub](https://github.com/edbfi/qflood){ class="header-links" target="_blank" rel="noopener" }
[:octicons-container-16: ghcr.io](https://github.com/users/edbfi/packages/container/package/qflood){ class="header-links" target="_blank" rel="noopener" }

[:octicons-link-16: Upstream Project](https://github.com/jesec/flood){ class="header-links" target="_blank" rel="noopener" }

<div class="image-logo"><img src="/img/image-logos/qflood.svg" alt="logo"></div>

!!! question "What is this?"

    This is a fork of Hotio's [rflood](https://hotio.dev/containers/rflood) Docker image, that uses qBittorrent instead of rtorrent. The qflood image provides a release build and a pinned nightly snapshot. The included [qBittorrent](https://github.com/userdocs/qbittorrent-nox-static) uses libtorrent v2.x.

???+ info "What is nightly?"

    Nightly uses a pinned snapshot from the [Flood rolling build](https://github.com/jesec/flood/actions/workflows/publish-rolling.yml). Updates are reviewed and tested on both architectures before manual publication.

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
<tr><td><div id="tag18292" onclick="CopyToClipboard('tag18292');return false;" class="tag-decoration">nightly</div><div id="tag1190" onclick="CopyToClipboard('tag1190');return false;" class="tag-decoration">nightly-e497ce5</div><div id="tag3500" onclick="CopyToClipboard('tag3500');return false;" class="tag-decoration">nightly-5.3.2--52330317090</div><div id="tag10478" onclick="CopyToClipboard('tag10478');return false;" class="tag-decoration">nightly-v5</div><div id="tag18945" onclick="CopyToClipboard('tag18945');return false;" class="tag-decoration">nightly-v5.3</div><div id="tag27793" onclick="CopyToClipboard('tag27793');return false;" class="tag-decoration">nightly-v5.3.2</div></td><td>Nightly snapshot</td><td><a href="https://github.com/edbfi/qflood/commit/e497ce5602e57ca6450bbd33d28e192120d51256" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/edbfi/qflood/actions/runs/52715471049" target="_blank">2026-12-30 08:51:23</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag15379" onclick="CopyToClipboard('tag15379');return false;" class="tag-decoration">release</div><div id="tag8135" onclick="CopyToClipboard('tag8135');return false;" class="tag-decoration">release-92346a1</div><div id="tag7256" onclick="CopyToClipboard('tag7256');return false;" class="tag-decoration">release-5.3.2--4.20.1</div><div id="tag2909" onclick="CopyToClipboard('tag2909');return false;" class="tag-decoration">release-v5</div><div id="tag14365" onclick="CopyToClipboard('tag14365');return false;" class="tag-decoration">release-v5.3</div><div id="tag22033" onclick="CopyToClipboard('tag22033');return false;" class="tag-decoration">release-v5.3.2</div></td><td>Releases</td><td><a href="https://github.com/edbfi/qflood/commit/92346a12e050c9b7bbb793e0e460bef43c9c6f25" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/edbfi/qflood/actions/runs/52854441071" target="_blank">2026-12-30 22:36:46</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name qflood \
        -p 8080:8080 \
        -p 3000:3000 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e LIBTORRENT="v2" \
        -e FLOOD_AUTH="true" \
        -e ARGS="" \
        -e FLOOD_ARGS="" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/edbfi/qflood
    ```

=== "compose"

    ```yaml linenums="1"
    services:
      qflood:
        container_name: qflood
        image: ghcr.io/edbfi/qflood
        ports:
          - "8080:8080"
          - "3000:3000"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - LIBTORRENT=v2
          - FLOOD_AUTH=true
          - ARGS
          - FLOOD_ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

## Connecting Flood to qBittorrent

With `FLOOD_AUTH=true`, create a Flood account and configure its qBittorrent connection at `http://127.0.0.1:8080` using the qBittorrent Web UI credentials. qBittorrent prints its temporary initial password in the container logs; set a persistent password in its preferences.

The optional `FLOOD_AUTH=false` mode expects qBittorrent to allow localhost access. This is an explicit configuration choice; the image does not change qBittorrent authentication settings automatically.

## Changing the WebUI port

Under certain circumstances it's required to run the WebUI on a different internal port, you can do that by modifying the environment variable `WEBUI_PORTS` accordingly. Use `8080/tcp,3000/tcp` by default: the first port is qBittorrent and the second is Flood. Update the published Docker ports to match any changes.

--8<-- "includes/wireguard.md"
