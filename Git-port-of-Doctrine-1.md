## Description

This repository is a 'complete' [`git-svn`](https://www.kernel.org/pub/software/scm/git/docs/git-svn.html) port of [svn.doctrine-project.org](http://svn.doctrine-project.org/), the original Subversion repository for version 1.x releases of the [Doctrine Project](https://en.wikipedia.org/wiki/Doctrine_(PHP)).

## Purpose

The aim of creating this port was to migrate the tags of Doctrine releases earlier than version 1.2.3, which seems to be the earliest version available in the official [doctrine/doctrine1](https://github.com/doctrine/doctrine1) port of the repo.

Having these tags available allows the repository to be packaged for use with a dependency manager such as [Composer](https://getcomposer.org/), which in turn facilitates an upgrade path for legacy projects that are dependent on early releases of Doctrine.

## Conversion Process

The conversion was executed on Friday 30/01/2015 using the tools and process outlined in the [Migrating to Git](https://www.atlassian.com/git/tutorials/migrating-overview) tutorial by Atlassian.

An annotated transcript of the commands executed will be provided shortly.
