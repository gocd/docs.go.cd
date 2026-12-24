---
description: GoCD pipeline groups administration
keywords: GoCD configuration, GoCD pipeline groups, pipeline group administration, pipeline groups, continuous delivery pipelines, CD pipelines
title: Pipeline Group Administration
---

# GoCD Pipeline Groups Administration

Pipeline Group Administrators in GoCD can add, remove and edit pipelines in their respective pipeline groups, and manage who can view, operate and administer those groups. They can do these operations via the UI or the APIs. They can also create templates and add package repositories with the help of plugins.

## Administration using UI

The Pipelines page for a pipeline group administrator looks as follows. The controls on the page allow them to edit, clone, delete and move any pipeline, and to edit the permissions of their pipeline groups.

![](../images/group_admin_config_ui.png)

## Administration using APIs

Pipeline group administrators can manage pipelines within their groups using the [Pipeline Config API](https://api.gocd.org/current/#pipeline-config), and the name and permissions of their groups using the [Pipeline Group Config API](https://api.gocd.org/current/#pipeline-group-config).

Pipelines can also be defined as code in a [configuration repository](../advanced_usage/pipelines_as_code.html), where the configuration repository's rules allow it to define pipelines in the group.

## Administration using Templates

The pipeline group administrator will be able to manage the templates from the template section. They will be able to create new templates and use existing pipeline templates.

![](../images/group_admin_template.png)

## Administration using Package Repository

The administrator will be able to add new package repositories. They can also use the existing package repositories that are configured by the GoCD system administrator. 

![](../images/group_admin_package_repo.png)
