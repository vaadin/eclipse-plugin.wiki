## Publication using Bender
Run [Eclipse - Publish to marketplace](https://bender.vaadin.com/buildConfiguration/Copilot_IdePlugins_EclipsePublishToMarketplace?mode=branches) bender job

It will build and publish plugin site to https://cdn.vaadin.com/eclipse-plugin.

After above is done, [Vaadin update site is updated](https://bender.vaadin.com/buildConfiguration/VaadinDesigner_BuildEclipseUpdateSite) automatically.

## Installing manually (update sites)

In Eclipse, go to `Help > Install new software...` and use one of following:

- https://cdn-origin.vaadin.com/eclipse-plugin - always up-to-date artifacts (in case of overwriting same version)
- https://cdn.vaadin.com/eclipse-plugin - official plugin-only update site
- https://vaadin.com/eclipse/preview - for testing, use [Build Eclipse Preview Update Site](https://bender.vaadin.com/admin/editBuild.html?id=buildType:VaadinDesigner_BuildEclipsePreviewUpdateSite)
- https://vaadin.com/eclipse - official site used in Marketplace 

<img width="670" height="320" alt="image" src="https://github.com/user-attachments/assets/5bcb3b41-715c-4080-9fdc-9bf803d1ac9a" />

## Marketplace

Plugin is available as a part of [Vaadin Tools](https://marketplace.eclipse.org/content/vaadin-tools). 

Contact in case of issues: Stepan, Marcin, Artur.