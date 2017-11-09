Drew Notes:
For main issue: 
In file compose/project.py these funcs seem important:
* def _get_convergence_plans
* def get_deps

For side issue:
In compose/config/config_schema_v3.5.json, it seems for the main purpose we just need to do type:string format:ipv4 and type:string format:ipv6, as they are predefined (http://json-schema.org/latest/json-schema-validation.html#rfc.section.8.3.4) Worst case we can use a regex somewhere online probably (https://gist.github.com/pyrocat101/7568655)