# About

This repository is a fork of
[ohsu-comp-bio/funnel](https://github.com/ohsu-comp-bio/funnel/)
that we use for developing a customised
[Task Execution Service](https://ga4gh.github.io/task-execution-schemas/docs/)
for the [European Genomic Data Infrastructure](https://gdi.onemilliongenomes.eu/)
(commonly referred to as the GDI).

## Our Goals With This Repo

1. Keep our codebase up-to-date with the latest changes from the upstream.
2. Develop our add-ons and customisation in a separate branch (`master-gdi`).
3. If a feature or fix could serve a wider audience, introduce the code to the ohsu-comp-bio repository.

## Release Strategy

Similarly to the original Funnel, we use semantic versioning.
Original Funnel versions contain three components: `<major>.<minor>.<patch>`.
Our releases add the fourth component, which starts with `1` and is increased by
one with very release that is based on the same upstream Funnel version.

We release only `amd64` and `arm64`
[Docker images](https://github.com/CERIT-SC/funnel-gdi/packages)
next to the GitHub repository.

Software binaries can also be built from the source code of the repository.

## GDI-Specific Usage Scenario

In the GDI, we envision a task execution service next to each infrastructure
that hosts some restricted genomic data. If it's legally difficult to move
genomic data to some external research environment, this approach enables
bringing data analysis scripts to the research data.

Researchers and medical doctors may request access to the data through the User
Portal of the GDI (development version [here](https://portal.dev.gdi.lu)). Data
access requests will be reviewed by multiple parties, including the
data-provider. Once the access has been approved, the users will be issued a
visa to access the data (see
[GA4GH Passports](https://www.ga4gh.org/product/ga4gh-passports/)).

Authorised researchers will find the local task execution service to use by the
e-mail received when access was approved. Alternatively, there can be a central
task execution service, an aggregator, that interacts with the local task
execution services.

Researchers authenticate via a central authentication service, such as
[Life Science AAI](https://lifescience-ri.eu/), which also support the
[GA4GH Passports](https://www.ga4gh.org/product/ga4gh-passports/) standard.
This means that the services implement the
[OpenID Connect Protocol](https://auth0.com/docs/authenticate/protocols/openid-connect-protocol)
(OIDC) for requesting user authentication and for obtaining details (including
passports and visas) about its authenticated users.

Although Task Execution Service and Funnel are not directly related to the
GA4GH Passport standard, it is important that it would know how to interact
with storages that support it (e.g.
[sensitive-data-archive](https://github.com/neicnordic/sensitive-data-archive/)
and
[GA4GH htsget](https://www.ga4gh.org/product/htsget/)). Therefore, in the GDI,
we need to add support for these storages.

In addition, some storages may serve data, which is encrypted according to the
[Crypt4gh specification](https://samtools.github.io/hts-specs/crypt4gh.pdf).
The Task Execution Service does not specify the support for different data
retrieval protocols. Retrieving the data could be delegated to researchers who
would have to decompress and decrypt the data using their own scripts. However,
it would make using the service harder for its end-users. Therefore, in the GDI
we need these features baked into the product while we still need to figure out
how to simplify adding more data-retrieval protocols in the future.

Another important aspect for the GDI is the data release procedure: the files
produced during the research are not downloadable before they have been
reviewed by a designated party (e.g. the original data-provider). This could be
achieved through careful deployment where the output-files could be stored in
a designated S3 storage, where the researcher could list the files but not
download them until the permission is given after data review.

Some noteworthy aspects about GDI-specific task execution services:

1. Researchers must not see task executions of other users.
2. Administrators may see and cancel task executions of the researchers.
3. Administrators may use task execution logs for estimating usage costs.
4. Administrators define a small number of storages that researches may use for
   input and output files.
