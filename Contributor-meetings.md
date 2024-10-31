The Trino k8s operator project organizes regular meetings with contributors to improve collaboration with maintainers and among contributors. This space is used to plan upcoming meetings and provide meeting minutes after the event.

# General information

* Schedule is yet to be determined.
* Anyone can attend. 
* Contact Manfred Moser on [Trino slack](https://trino.io/slack) for an invite. 
* Meeting details are also announced on [slack](https://trino.io/slack) in the k8s-operator-dev channel.
* Topics can be suggested prior to the event by updating this page, message on the slack channel, or during the meeting.

# k8s operator kick off meeting, 30 Oct 2024

**Attendees**

[martint](https://github.com/martint), [dain](https://github.com/dain), [electrum](https://github.com/electrum), [mosabua](https://github.com/mosabua),  [nineinchnik](https://github.com/nineinchnik), [wendigo](https://github.com/wendigo), [oneonestar](https://github.com/oneonestar), [osscm](https://github.com/osscm), [sbernauer](https://github.com/sbernauer), [soenkeliebau](https://github.com/soenkeliebau), Marton Bod, Chad Chopper, Nikolay, Bugra Aparsian,  larissa mendes, genc, amber, mohammed

**Topics, notes, action items, decisions** 

High-level agenda is just introductions and then discussion on next steps

Intros (volunteered:

- Nikolay - from vkcloud interested in operator, currently helm chart
- chad chopper - genus - starburst customer, started on trino, want operator to
  manage open source trino, with gateway
- sbernauer, soenkeliebau - Stackabletech, have operator, interested in collaboration and idea exchange
- manish, marton - Apple, have operator, running it in prod for 3-4 years, interested to collab and cont
- genc, mohammed, amber - canonical, ubuntu, have a operator, charm, 
- nineinchnik - helm chart maintainer, starburst
- wendigo - listening, trino maintainer, client protocol
- oneonestart - trino gateway maintainer, line yahoo, have operator for 6 years
- bugra aparsian - peaka, use helm charts, open to contribute
- larissa mendes - uses helm charts, interested in contributing

Info from different existing operators:

Mohammed, Genc, and Amber - Canonical

charm, juju as tool, python wrapper around app, so it can work with
other apps, similar to operator, parallel, not really an standard operator, can
also work for VM, has some scaling, juju/charm - lifecycle mgt on top of k8s
cluster, also manages relation to other applications, for example integration
with ranger, open source

sbernauer - Stackabletech

multiple operators at stackable, unified way for all
products (not just trino), written in rust, one operator is trino, request for
graceful shutdown, fte, deeper catalog integration (separate CRD), each catalog
a k8s object, also can make catalog props required (e.g. metastore iceberg s3),
common authentication class (for example ldap server), OPA, Superset, HMS,
unified logging and monitoring (with prometheus), openshift certified (use for
onprem) no autoscaling, manual scaling, enable/disable cluster (boolean flag),
integration with trino-lb

oneonestar - Line

internal only k8s operator, heavily integrated with internal systems,
created before helm chart existed, written in go, crd for trino cluster, some
automation on top, rolling update with trino gateway, secret injection from
internal systems

osscm - Apple

internal k8s operator at Apple, started with helm chart, needed to maintain many
variations, internal aws and gcp, around 4 years ago, used go lang for native
integration with k8s, flink operator and spark operators are open source, 
similar features like line/yahoo and stackable, allow custom catalogs, autoscaling,
multiple init containers for secrets, search and so on, support for sidecars, 
want to open source trino one

manfred, wendigo

starburst has operator in galaxy, heavily customized and specialized for Starburst Galaxy

Discussion topics

soenke

go closest to k8s, but go no better than any other language, give you a
skeleton, 

dain

Starburst ones are written in java, completely fine, given trino community, 
only go and java are really an option, different operators all have very goals, 
important to figure out what vision is for the k8s operator,
suggestion - start simple and go from there, 
minimal things, and like to have for later

sbernauer

crd for operators is very important, different objects for catalog, auth, and so on
maybe look at crds that all have created - so we can look and find,

nikolay - crd, look at events, as signal to other apps like trino gateway, 


Actions items

* mosabua to arrange TCB with Canoncical about Juju and Charm since quite different from k8s operator
* mosabua to arrange follow up meeting and figure out collaboration
* create separate slack channel for collab - done - k8s-operator-dev
* create repo for minutes on wiki and design and discussion in issues - trino-k8s-operator
































