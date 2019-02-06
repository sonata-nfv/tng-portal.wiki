# Mockups and workflow

A separate, independent version of the portal for network service developers, providing a seamless, graphical workflow using the SDK tools. Affected issues:

* https://github.com/sonata-nfv/tng-portal/issues/243
* https://github.com/sonata-nfv/tng-sdk-project/issues/54

Visualization of the envisioned graphical workflow with the new portal. Also info on corresponding REST calls to the SDK microservices.

1. Descriptor generation: Fill high-level information and click "generate"
   ![mockups-Descriptor generation](https://github.com/StefanUPB/tng-portal/blob/udp/docs/mockups/descriptor-generation.png)
   tng-project REST API: [Swagger doc](http://swagger.peuster.de/?url=https://raw.githubusercontent.com/sonata-nfv/tng-sdk-project/master/docs/rest_api.json#/) (TODO: Update with response format)
   * POST to `<sdk-env>:5098/api/v1/projects` with high-level info creates a new project with generated descriptors
   * Clicking "Skip" is equivalent to setting num. VNFs to 0 and creates a an empty project without descriptors
   * *Attention:* Currently, the REST API doesn't accept specific image names/types for the VNFs (see [#65](https://github.com/sonata-nfv/tng-sdk-project/issues/65)); so we can skip these fields in the GUI for now. Developers can then easily set them in the next view, where they manually edit the generated descriptors.
   * Returns the UUID of the project
2. Descriptor review and editing: View and edit generated descriptors (NSD, VNFDs for Tango and OSM). With yaml syntax highlighting (similar to [current descriptor generation GUI](http://sdk.5gtango.eu/)). Continue to project management.
   ![mockups-Descriptor review & edit](https://github.com/StefanUPB/tng-portal/blob/udp/docs/mockups/descriptor-review.png)
   * GET to `<sdk-env>:5098/api/v1/projects/<uuid>/files` with the returned UUID returns a list of files
   * TODO: How to access the actual files themselves?
3. Project management: View & edit project metadata (name, description, etc). View project status (number and kind of files). View, add, remove files - maybe even edit text files/descriptors online. Download zipped project. Continue to validation.
   ![mockups-Project](https://github.com/StefanUPB/tng-portal/blob/udp/docs/mockups/project.png)
   * GET to `<sdk-env>:5098/api/v1/projects/<uuid>` with the project UUID returns the project manifest (including metadata)
     * TODO: Update project metadata in manifest with PUT
     * TODO: Also return a summary of the project status similar to the CLI call `tng-project -p name --status`
   * GET to `<sdk-env>:5098/api/v1/projects/<uuid>/files` with the project UUID returns a list of files that can then be displayed in the "Project files" view
   * POST to `<sdk-env>:5098/api/v1/projects/<uuid>/files` with a file as argument adds a new file to the project
     * TODO: Delete individual files
     * TODO: Update individual files
   * TODO: Endpoint for downloading zipped project? Or is this unnecessary if we can download the package later?
4. Validation: Validate syntax, integrity, topology, custom of project descriptors. Show a progress bar and checks for completed tests as well as potential (error) output. Continue to existing validation GUI.
   ![mockups-Validate](https://github.com/StefanUPB/tng-portal/blob/udp/docs/mockups/validation.png)
   * TODO (Quobis): Is there a REST API already? Any Swagger doc?
5. Packaging: Package the project (showing a project bar and packaging output). Download the final package or upload it to 5GTANGO or OSM.
   ![mockups-Package](https://github.com/StefanUPB/tng-portal/blob/udp/docs/mockups/package.png)
   Packager REST API: [Wiki documentation with Swagger link](https://github.com/sonata-nfv/tng-sdk-package/wiki/APIs)
   * POST to `/v1/projects` uploads and packages an existing project (how? as zip?)
   * GET to `/v1/packages/status/<uuid>` gets the packaging status for the process with the specified UUID
     * TODO: Does this provide packaging output/error log?
6. Upload?

All mockups were sketched with draw.io: [Source file](https://github.com/StefanUPB/tng-portal/blob/udp/docs/mockups/mockups.xml)


## Discussion and comments

* Stefan: Feel free to comment below