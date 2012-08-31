# ibrowse

ibrowse is an HTTP client written in Erlang.

Current version : **4.0.0**

# Startup

```erlang
application:start(ibrowse).
```
OR
```erlang
ibrowse:start().
```
# Shutdown
```erlang
application:stop(ibrowse).
```
OR

```erlang
ibrowse:stop().
```
# Configuration

ibrowse on start up reads configuration from a file called `ibrowse.conf` which should be located in `$ROOTDIR/lib/ibrowse-VSN/priv/`. The following configuration parameters are supported.

<table>
<tr>
  <th>Name</th>
  <th>Data type</th>
  <th>Default value</th>
  <th>Description</th>
</tr>
<tr>
  <td>download_dir</td>
  <td>string()</td>
  <td>The current working directory for the erlang node</td>
  <td>The directory within which to save downloaded files.</td>
</tr>
<tr>
  <td>max_headers_size</td>
  <td>integer()</td>
  <td>infinity</td>
  <td>The maximum size of response headers which ibrowse should accept.</td>
</tr>
<tr>
  <td>inactivity_timeout</td>
  <td>integer() - milliseconds</td>
  <td>infinity</td>
  <td>The amount of time a connection is kept alive while waiting for some activity to happen. If requests are currently in progress, and no data is received on the socket for this period of time, ibrowse will fail all requests pipelined on this connection and return appropriate errors back to the client processes.</td>
</tr>
<tr>
  <td>{options,Host,Port}</td>
  <td>[ibrowse_option(),...]</td>
  <td>[]</td>
  <td>Options controlling ibrowse behaviour when communication with a specific web server. `ibrowse_option()` is documented in the table below.</td>
</tr>
<tr>
  <td>{options,global}</td>
  <td>[ibrowse_option(),...]</td>
  <td>[]</td>
  <td>Options controlling ibrowse behaviour when communication with web servers where specific options haven't been defined.</td>
</tr>
</table>

## ibrowse_option() ##

<table>
<tr>
  <th>Name</th>
  <th>Data type</th>
  <th>Description</th>
</tr>
<tr>
  <td>max_sessions</td>
  <td>integer()</td>
  <td>The maximum number of connections to open towards the specified web server.</td>
</tr>
<tr>
  <td>max_pipeline_size</td>
  <td>integer()</td>
  <td>The maximum number of requests to pipeline on a single connection towards the specified web server.</td>
</tr>
</table>

## rescan_config/0 ##




# API