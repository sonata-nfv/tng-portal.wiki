This page contains the routes configuration to reach the different services offered by the Portal.

# Routes configuration

The routes to the endpoints used for this project are defined as follows:

```
export class ConfigService {
	baseSP = window.location.origin + '/api/v3/';
	baseVNV = window.location.origin + '/api/v3/';
	roles = 'users/roles';
	register = 'users/';
	login = 'users/sessions/';
	services = 'services';
	requests = 'requests';
	serviceRecords = 'records/services';
	platformUptime = 'records/services/uptime';
	functionRecords = 'records/functions';
	licenses = 'slas/licenses';
	buyLicense = 'slas/licenses/buy';
	licenseStatus = 'slas/licenses/status';
	packages = 'packages';
	slaTemplates = 'slas/templates';
	slaAgreements = 'slas/agreements';
	slaViolations = 'slas/violations';
	guarantees = 'slas/configurations/guaranteesList';
	flavors = 'slas/configurations/deploymentflavours';
	functions = 'functions';
	slicesTemplates = 'slices';
	slicesInstances = 'slice-instances';
	testPlans = 'tests/plans';
	testPlansTests = 'tests/plans/tests';
	testPlansServices = 'tests/plans/services';
	testDescriptors = 'tests/descriptors';
	testExecute = 'tests/plans';
	testExecutions = 'tests/results';
	placementPolicies = 'policies/placement';
	runtimePolicies = 'policies';
	runtimePoliciesUI = 'policies/ui';
	runtimePoliciesBind = 'policies/bind/';
	runtimePoliciesClone = 'policies/clone/';
	runtimePoliciesDefault = 'policies/default/';
	runtimePoliciesActions = 'policies/actions';
	vimSettings = 'settings/vims';
	vimOpenstackSettings = 'settings/vims/heat';
	vimK8sSettings = 'settings/vims/k8s';
	wimSettings = 'settings/wims';
	tapiSettings = 'settings/wims/tapi';
	platformSettings = 'settings/platforms';
	graphs = 'monitoring/graphs';
	monitoringData = 'monitoring/data/services';
}
```

In a production deployment of the Portal, the base routes `baseSP` and `baseVNV` are defined as the protocol, the domain name and the port number where the Portal is deployed plus the "/api/v3/" route to reach the endpoints offered by the actual version of the `tng-api-gtw`.

In case the Portal is launched locally for development, the base routes are automatically configured to reach `http://pre-int-sp-ath.5gtango.eu:32002/api/v3/` endpoints for the Service Platform, and `http://pre-int-vnv-bcn.5gtango.eu:32002/api/v3/` for the V&V platform.