ADS IOC
=======

`ads-ioc` is an IOC template for Beckhoff TwinCAT ADS-based deployments in the
LCLS PCDS group at SLAC.

That fork contains support for communicating with specifically structured
TwinCAT projects using the ADS protocol.

This is set up to build on the LCLS PCDS NFS-accessible machines. This will not
build on older operating systems such as rhel5 and rhel6. It does not need any
specific environment variable set, just type `make`. You can probably get it to
build in other environments by modifying the `RELEASE_SITE` file appropriately.


Dependencies
============

* [asyn](https://github.com/epics-modules/asyn)
* ads (ESS [m-epics-twincat-ads](https://bitbucket.org/europeanspallationsource/m-epics-twincat-ads))
* EthercatMcSupport (ESS [m-epics-ethercatmc](https://bitbucket.org/europeanspallationsource/m-epics-ethercatmc))
* EPICS motor record (ESS fork [ess-R6.9.x](https://bitbucket.org/europeanspallationsource/m-epics-motor/src/ess-6.9.x/))
* [iocAdmin + devIocStats](https://github.com/epics-modules/iocStats)
* [autosave](https://github.com/epics-modules/autosave)
* [calc](https://github.com/epics-modules/calc)

TwinCAT motor limit alarms
=========================

The `tcmotor` record defaults to `HLSV=NO_ALARM`, like the motor record.
Set `HLSV` to `MINOR` or `MAJOR` to alarm on either limit switch or on a
target (`VAL`) outside the configured `HLM`/`LLM` range. High conditions
report `HIGH`, low conditions report `LOW`, and high takes precedence when
both are active. Two zero limits mean unconfigured soft limits. `LLSV` and
`LSV` do not control these alarms. `LVIO` separately reports whether the
readback is outside the configured range, regardless of `HLSV`. As in the
motor record, an enabled limit alarm takes precedence over the PLC error
`STATE` alarm; input link failures can still raise `INVALID`.

The limit inputs are derived from the PLC's forward/backward enabled signals;
verify those signals represent the desired limit conditions. `tcmotor` does
not yet implement the motor record's dial coordinates or `DIR` conversion.

EtherCAT terminal state requests
================================

When a TwinCAT project contains EtherCAT boxes, `pytmc` generates a separate
`*_EtherCAT.db` with device-state (`State_RBV`), link-state (`Link_RBV`), and
requested-state (`State_SP`) records. Device state requests use the EtherCAT
master ADS port and support `BOOTSTRAP`, `INIT`, `PREOP`, `SAFEOP`, and `OP`.
The link-state enum reports individual status flags and uses `MULTIPLE_FLAGS`
when more than one link flag is set.

Request records start disabled. The generated
`*_ethercat_state_access.cmd` IOC-shell file lists each terminal by ADS port
and project name; uncomment all three `epicsEnvSet` lines for a terminal to
permit writes. They select the record's access-security group and clear
`DISP` and `DISA` before database loading. This group also prevents caputs to
the gate fields for terminals that remain denied. `DISP` blocks request
caputs by default, and `DISA`/`DISV` disable internal record processing while
denied. Requests use the `NO_WRITE` and `DEFAULT` access groups from
`unrestricted.acf`.

The driver discovers the EtherCAT master AMS Net ID from the PLC ADS I/O
device list by default. Set `ETHERCAT_MASTER_AMS_NET_ID` in an IOC's
`Makefile.ioc` to override discovery. If discovery fails or does not find
exactly one configured I/O device, the driver derives the fallback by replacing
the PLC AMS Net ID's final two components with `2.1`. Set
`ETHERCAT_STATE_SCAN_SECONDS` in the same Makefile to adjust the device/link
readback scan period; it defaults to two seconds.
The same `Makefile.ioc` sets `GENERATE_ETHERCAT_STATE_DB := 1` by default.
Set it to `0` to omit the generated EtherCAT state/link database and its
IOC-shell access configuration from the startup script.
The generated file is installed only when missing. During each IOC build, the
generated Makefile runs `pytmc ethercat_access ... --patch --yes` to reconcile
the terminal list while retaining access assignments for terminals that remain
in the project. New terminals keep their default-deny settings. Set
`PATCH_ETHERCAT_ACCESS := 0` in the IOC's `Makefile` to disable automatic
patching. Use
`pytmc ethercat_access project.tsproj --config path/to/*_ethercat_state_access.cmd`
to print the effective per-terminal caput and internal-processing access.

Logging
=======

Logging configuration is handled externally by way of the shared
`pre_linux.cmd` (i.e., pre-iocInit) script:

```
# Send log messages to logstash:
epicsEnvSet("EPICS_IOC_LOG_INET", "ctl-logsrv01.pcdsn")
epicsEnvSet("EPICS_IOC_LOG_PORT", "7004")

# The following prefix is *required* for logstash to know which IOC is sending
# the message.  This *cannot* be modified without changes to the logstash
# configuration.
iocLogPrefix("IOC=${IOC} ")

# Send caPutLog messages to logstash:
epicsEnvSet("EPICS_CAPUTLOG_HOST", "ctl-logsrv01.pcdsn")
epicsEnvSet("EPICS_CAPUTLOG_PORT", "7011")
```

For now, post-init settings are handled on a per-IOC basis. However, a similar
change may be used in the future for a post-`iocInit()` script which would
enable logging outside of `ads-ioc`:

```
# Enable logging
iocLogInit()

# Configure and start the caPutLogger after iocInit
epicsEnvSet(EPICS_AS_PUT_LOG_PV, "${IOC}:caPutLog:Last")

# caPutLogInit("HOST:PORT", config)
# config options:
#       caPutLogNone       -1: no logging (disable)
#       caPutLogOnChange    0: log only on value change
#       caPutLogAll         1: log all puts
#       caPutLogAllNoFilter 2: log all puts no filtering on same PV
caPutLogInit("${EPICS_CAPUTLOG_HOST}:${EPICS_CAPUTLOG_PORT}", 0)
```

Related tools
=============

* [pytmc](https://github.com/slaclab/pytmc)
* [ads-deploy](https://github.com/slaclab/ads-deploy)
