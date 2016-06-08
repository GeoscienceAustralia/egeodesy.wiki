table_name | description | foreign keys to
-----------|-------------|----------------
clock_configuration            |  | 
cors_site                      |  | monument, site
databasechangelog              | liquibase change log - tracks database version and history | n/a
databasechangeloglock          | liquibase change lock - used a build time  | n/a
domain_event                   |  | audit trail of application events | site_updated, site_log_received, invalid_site_log_received, weekly_solution_available
equipment                      |  | 
equipment_in_use               |  | 
gnss_antenna_configuration     |  | 
gnss_receiver_configuration    |  | 
humidity_sensor                |  | 
humidity_sensor_configuration  |  | 
invalid_site_log_received      |  | 
monument                       |  | 
node                           |  | 
position                       |  | 
responsible_party              |  | 
setup                          |  | 
site                           |  | 
site_log_received              |  | 
site_updated                   |  | 
sitelog_collocationinformation |  | 
sitelog_frequencystandard      |  | 
sitelog_gnssantenna            |  | 
sitelog_gnssgreceiver          |  | 
sitelog_humiditysensor         |  | 
sitelog_localepisodicevent     |  | 
sitelog_mutlipathsource        |  | 
sitelog_otherinstrumentation   |  | 
sitelog_pressuresensor         |  | 
sitelog_radiointerference      |  | 
sitelog_signalobstraction      |  | 
sitelog_site                   |  | 
sitelog_surveyedlocaltie       |  | 
sitelog_temperaturesensor      |  | 
sitelog_watervaporsensor       |  | 
weekly_solution                |  | 
weekly_solution_available      |  | 
spatial_ref_sys                |  | 