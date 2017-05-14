# Mles - what is it about?

## Overview

**Mles** (_Modern Lightweight channEl Service_) is a lightweight, robust and blazingly fast authenticated distributed publish/subscribe data service based on Rust, Tokio and Serde. It works seamlessly with IPv4 or IPv6 on TCP, which provides its reliable data transfer backbone.

Mles is based on _Mles protocol_ (IANA port #8077) which has lightweight header structure, lock-free server implementation (no blocking!) and strong session authentication between Mles client and server. With its two layer authentication (1. level: server-client, 2. level: client-client) it also provides possibility for clients to authenticate each others independently from servers.

Mles data structure is based on CBOR (Concise Binary Object Representation). It consists of (_uid, channel, message_) value triplet where _uid_ and _channel_ are UTF-8 Strings and _message_ can be of any type of payload.

Mles example client provides also simple WebSocket proxy implementation. See <readme-link-here> for further details.

## Use cases

TBD
