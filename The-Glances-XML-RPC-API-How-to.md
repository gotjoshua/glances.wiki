**Only for Glances v2.x or higher !**

Glances API is based on a **XMLRPC server**.

# Server side

    $ glances -s

    Glances server is running on 0.0.0.0:61209

By default, Glances server listens to the TCP port 61209. You can change it using the -p <port> option.

# Client side

Implementation example using the Python xmlrpclib:

Connect to the XMLRPC server:

 In[1]: `import xmlrpclib`

 In[2]: `s = xmlrpclib.ServerProxy('http://localhost:61209')`

List all the available plugins on the server side:

 <details>
<summary>In[5]: `s.getAllPlugins()`</summary>

Out[5]:
```js
[
  "load",
  "help",
  "memswap",
  "processlist",
  "uptime",
  "monitor",
  "percpu",
  "system",
  "diskio",
  "core",
  "fs",
  "mem",
  "alert",
  "psutilversion",
  "hddtemp",
  "sensors",
  "now",
  "network",
  "allmoni.__repr__",
  "processcount",
  "batpercent",
  "cpu"
];
```
</details>
Get all the stats in a single dictionary:

 <details>
<summary>In[8]: `s.getAll()`</summary>

Out[8]:
```js
{
  "load":{
    "cpucore":4,
    "min1":0.17,
    "min5":0.37,
    "min15":0.44
  },
  "core":{
    "phys":1,
    "log":4
  },
  "uptime":"8 days, 20:51:07",
  "fs":[
    {
      "mnt_point":"/",
      "used":84199976960,
      "percent":34.6,
      "device_name":"/dev/sda2",
      "fs_type":"ext4",
      "size":243020783616
    },
    {
      "mnt_point":"/boot/efi",
      "used":3510272,
      "percent":0.7,
      "device_name":"/dev/sda1",
      "fs_type":"vfat",
      "size":535805952
    }
  ],
  "monitor":[
    {
      "regex":".*python.*",
      "count":6,
      "description":"Python programs",
      "countmin":null,
      "command":null,
      "result":"CPU: 1.3% | MEM: 6.1%",
      "countmax":null
    },
    {
      "regex":".*xeyes.*",
      "count":0,
      "description":"Famous Xeyes",
      "countmin":"1",
      "command":null,
      "result":"CPU: 0.0% | MEM: 0.0%",
      "countmax":null
    }
  ],
  "percpu":[
    {
      "softirq":0.0,
      "iowait":0.3529731197397322,
      "system":2.905240293241723,
      "idle":92.94053760534734,
      "user":3.7740972033720044,
      "irq":0.027151778441532704,
      "steal":0.0,
      "nice":0.0
    },
    {
      "softirq":0.0,
      "iowait":0.2436383324309774,
      "system":1.570113697888942,
      "idle":95.10016242555862,
      "user":3.059014618297888,
      "irq":0.027070925825678046,
      "steal":0.0,
      "nice":0.0
    },
    {
      "softirq":0.0,
      "iowait":0.13542795232936913,
      "system":1.4084507042253696,
      "idle":94.63705308776072,
      "user":3.7919826652237596,
      "irq":0.027085590465868052,
      "steal":0.0,
      "nice":0.0
    },
    {
      "softirq":0.0,
      "iowait":0.24363833243095337,
      "system":0.7309149972928121,
      "idle":95.45208446128068,
      "user":3.573362208986534,
      "irq":0.0,
      "steal":0.0,
      "nice":0.0
    }
  ],
  "mem":{
    "available":5270933504,
    "used":3002662912,
    "cached":2955857920,
    "percent":36.3,
    "free":5270933504,
    "inactive":2042101760,
    "active":3487334400,
    "total":8273596416,
    "buffers":178614272
  },
  "sensors":[
    {
      "type":"temperature_core",
      "value":27,
      "label":"temp1"
    },
    {
      "type":"temperature_core",
      "value":29,
      "label":"temp2"
    },
    {
      "type":"temperature_core",
      "value":58,
      "label":"Physical id 0"
    },
    {
      "type":"temperature_core",
      "value":56,
      "label":"Core 0"
    },
    {
      "type":"temperature_core",
      "value":59,
      "label":"Core 1"
    },
    {
      "type":"battery",
      "value":73,
      "label":"Battery (%)"
    }
  ],
  "system":{
    "linux_distro":"Ubuntu 14.04",
    "platform":"64bit",
    "os_name":"Linux",
    "hostname":"xps",
    "os_version":"3.13.0-24-generic"
  },
  "alert":[

  ],
  "psutilversion":[
    2,
    1,
    0
  ],
  "memswap":{
    "used":41889792,
    "percent":0.5,
    "free":8448425984,
    "sout":61145088,
    "total":8490315776,
    "sin":5386240
  },
  "diskio":[
    {
      "time_since_update":37.00421190261841,
      "read_bytes":851968,
      "write_bytes":2134016,
      "disk_name":"sda2"
    },
    {
      "time_since_update":37.00421190261841,
      "read_bytes":0,
      "write_bytes":0,
      "disk_name":"sda3"
    },
    {
      "time_since_update":37.00421190261841,
      "read_bytes":0,
      "write_bytes":0,
      "disk_name":"sda1"
    }
  ],
  "hddtemp":[

  ],
  "processcount":{
    "zombie":2,
    "running":1,
    "total":227,
    "thread":567,
    "sleeping":225
  },
  "batpercent":[
    {
      "value":73,
      "label":"Battery (%)"
    }
  ],
  "now":"2014-05-30 18:11:58",
  "processlist":[
    {
      "username":"root",
      "status":"S",
      "cpu_times":[
        4.36,
        2.47
      ],
      "name":"init",
      "memory_percent":0.0819338974147999,
      "cpu_percent":0.0,
      "pid":1,
      "io_counters":[
        0,
        0,
        0,
        0,
        0
      ],
      "cmdline":"/sbin/init",
      "memory_info":[
        6778880,
        38236160
      ],
      "time_since_update":37.004262924194336,
      "nice":0
    },
    {
      "username":"root",
      "status":"S",
      "cpu_times":[
        0.0,
        0.08
      ],
      "name":"kthreadd",
      "memory_percent":0.0,
      "cpu_percent":0.0,
      "pid":2,
      "io_counters":[
        0,
        0,
        0,
        0,
        0
      ],
      "cmdline":"",
      "memory_info":[
        0,
        0
      ],
      "time_since_update":37.004262924194336,
      "nice":0
    }
  ],
  "cpu":{
    "softirq":0.0,
    "iowait":0.2,
    "system":1.7,
    "guest":0.0,
    "idle":94.5,
    "user":3.5,
    "guest_nice":0.0,
    "irq":0.0,
    "steal":0.0,
    "nice":0.0
  },
  "network":[
    {
      "tx":15688,
      "cumulative_rx":164472551,
      "rx":15688,
      "cumulative_cx":328945102,
      "time_since_update":37.02545785903931,
      "cx":31376,
      "cumulative_tx":164472551,
      "interface_name":"lo"
    },
    {
      "tx":0,
      "cumulative_rx":5180644,
      "rx":0,
      "cumulative_cx":231328829,
      "time_since_update":37.02545785903931,
      "cx":0,
      "cumulative_tx":226148185,
      "interface_name":"docker0"
    },
    {
      "tx":21124,
      "cumulative_rx":6809114787,
      "rx":24104,
      "cumulative_cx":10178000057,
      "time_since_update":37.02545785903931,
      "cx":45228,
      "cumulative_tx":3368885270,
      "interface_name":"wlan0"
    }
  ],
  "help":null
}
```
</details>
Get all the limits set by the server:

 <details>
<summary>In[9]: `s.getAllLimits()`</summary>

Out[9]:

```js
{  
  "load":{  
    "load_critical":5.0,
    "load_careful":0.7,
    "load_warning":1.0
  },
  "help":{  

  },
  "memswap":{  
    "memswap_careful":50.0,
    "memswap_critical":90.0,
    "memswap_warning":70.0
  },
  "processlist":{  
    "processlist_cpu_critical":90.0,
    "processlist_cpu_warning":70.0,
    "processlist_mem_critical":90.0,
    "processlist_mem_warning":70.0,
    "processlist_mem_careful":50.0,
    "processlist_cpu_careful":50.0
  },
  "uptime":{  

  },
  "monitor":{  

  },
  "percp":{  
    "percpu_system_warning":70.0,
    "percpu_user_critical":90.0,
    "percpu_user_careful":50.0,
    "percpu_system_careful":50.0,
    "percpu_iowait_careful":50.0,
    "percpu_iowait_critical":90.0,
    "percpu_system_critical":90.0,
    "percpu_iowait_warning":70.0,
    "percpu_user_warning":70.0
  },
  "system":{  

  },
  "diskio":{  

  },
  "core":{  

  },
  "fs":{  
    "fs_careful":50.0,
    "fs_critical":90.0,
    "fs_warning":70.0
  },
  "raid":{  

  },
  "mem":{  
    "mem_careful":50.0,
    "mem_warning":70.0,
    "mem_critical":90.0
  },
  "alert":{  

  },
  "psutilversion":{  

  },
  "hddtemp":{  

  },
  "sensors":{  
    "sensors_temperature_hdd_critical":60.0,
    "sensors_temperature_hdd_warning":52.0,
    "sensors_temperature_core_careful":60.0,
    "sensors_temperature_core_critical":80.0,
    "sensors_temperature_core_warning":70.0,
    "sensors_battery_careful":80.0,
    "sensors_temperature_hdd_careful":45.0,
    "sensors_battery_warning":90.0,
    "sensors_battery_critical":95.0
  },
  "now":{  

  },
  "docker":{  

  },
  "network":{  

  },
  "processcount":{  

  },
  "batpercent":{  

  },
  "cp":{  
    "cpu_user_careful":50.0,
    "cpu_user_critical":90.0,
    "cpu_system_careful":50.0,
    "cpu_user_warning":70.0,
    "cpu_steal_critical":90.0,
    "cpu_iowait_warning":70.0,
    "cpu_system_critical":90.0,
    "cpu_system_warning":70.0,
    "cpu_iowait_careful":50.0,
    "cpu_steal_careful":50.0,
    "cpu_steal_warning":70.0,
    "cpu_iowait_critical":90.0
  }
}
```
</details>
Get all the plugins views (useful to display stats with alert):

 <details>
<summary>In[9]: `s.getAllViews()`</summary>

Out[9]:

```js
{  
  "load":{  
    "cpucore":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "min1":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "min5":{  
      "decoration":"OK",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "min15":{  
      "decoration":"OK_LOG",
      "optional":false,
      "additional":false,
      "splittable":false
    }
  },
  "help":{  

  },
  "memswap":{  
    "used":{  
      "decoration":"OK_LOG",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "percent":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "free":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "sout":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "total":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "sin":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    }
  },
  "processlist":{  

  },
  "uptime":{  

  },
  "monitor":{  

  },
  "percp":{  

  },
  "system":{  

  },
  "diskio":{  
    "sda2":{  
      "key":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "time_since_update":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "read_bytes":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "write_bytes":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "disk_name":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    },
    "sda3":{  
      "key":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "time_since_update":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "read_bytes":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "write_bytes":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "disk_name":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    },
    "sda1":{  
      "key":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "time_since_update":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "read_bytes":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "write_bytes":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "disk_name":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    }
  },
  "core":{  

  },
  "fs":{  
    "/boot/efi":{  
      "mnt_point":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "used":{  
        "decoration":"OK",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "percent":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "free":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "device_name":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "fs_type":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "key":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "size":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    },
    "/":{  
      "mnt_point":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "used":{  
        "decoration":"CAREFUL",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "percent":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "free":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "device_name":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "fs_type":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "key":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "size":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    }
  },
  "raid":{  

  },
  "mem":{  
    "available":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "used":{  
      "decoration":"OK_LOG",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "cached":{  
      "decoration":"DEFAULT",
      "optional":true,
      "additional":false,
      "splittable":false
    },
    "percent":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "free":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "inactive":{  
      "decoration":"DEFAULT",
      "optional":true,
      "additional":false,
      "splittable":false
    },
    "active":{  
      "decoration":"DEFAULT",
      "optional":true,
      "additional":false,
      "splittable":false
    },
    "total":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "buffers":{  
      "decoration":"DEFAULT",
      "optional":true,
      "additional":false,
      "splittable":false
    }
  },
  "alert":{  

  },
  "psutilversion":{  

  },
  "hddtemp":{  

  },
  "sensors":{  
    "Physical id 0":{  
      "type":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "value":{  
        "decoration":"OK",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "label":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    },
    "temp2":{  
      "type":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "value":{  
        "decoration":"OK",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "label":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    },
    "temp1":{  
      "type":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "value":{  
        "decoration":"OK",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "label":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    },
    "Core 1":{  
      "type":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "value":{  
        "decoration":"OK",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "label":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    },
    "Core 0":{  
      "type":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "value":{  
        "decoration":"OK",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "label":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    },
    "Battery (%)":{  
      "type":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "value":{  
        "decoration":"OK",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "label":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    }
  },
  "now":{  

  },
  "docker":{  

  },
  "network":{  
    "lo":{  
      "tx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cumulative_rx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "rx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cumulative_cx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "time_since_update":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cumulative_tx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "key":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "interface_name":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    },
    "veth374f":{  
      "tx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cumulative_rx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "rx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cumulative_cx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "time_since_update":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cumulative_tx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "key":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "interface_name":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    },
    "wlan0":{  
      "tx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cumulative_rx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "rx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cumulative_cx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "time_since_update":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cumulative_tx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "key":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "interface_name":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    },
    "docker0":{  
      "tx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cumulative_rx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "rx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cumulative_cx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "time_since_update":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "cumulative_tx":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "key":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      },
      "interface_name":{  
        "decoration":"DEFAULT",
        "optional":false,
        "additional":false,
        "splittable":false
      }
    }
  },
  "processcount":{  

  },
  "batpercent":{  

  },
  "cp":{  
    "softirq":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "iowait":{  
      "decoration":"OK_LOG",
      "optional":true,
      "additional":false,
      "splittable":false
    },
    "system":{  
      "decoration":"OK_LOG",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "guest":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "idle":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "user":{  
      "decoration":"OK_LOG",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "guest_nice":{  
      "decoration":"DEFAULT",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "irq":{  
      "decoration":"DEFAULT",
      "optional":true,
      "additional":false,
      "splittable":false
    },
    "total":{  
      "decoration":"OK_LOG",
      "optional":false,
      "additional":false,
      "splittable":false
    },
    "steal":{  
      "decoration":"OK",
      "optional":true,
      "additional":false,
      "splittable":false
    },
    "nice":{  
      "decoration":"DEFAULT",
      "optional":true,
      "additional":false,
      "splittable":false
    }
  }
}
```
</details>
Get the monitored process list

 <details>
<summary>In[13]: `s.getAllMonitored()`</summary>

Out[13]:

```js
[
  {
    regex: ".*python.*",
    count: 6,
    description: "Python programs",
    countmin: null,
    command: null,
    result: "CPU: 5.3% | MEM: 6.1%",
    countmax: null
  },
  {
    regex: ".*xeyes.*",
    count: 0,
    description: "Famous Xeyes",
    countmin: "1",
    command: null,
    result: "CPU: 0.0% | MEM: 0.0%",
    countmax: null
  }
];
```
</details>
Get system information:

 <details>
<summary>In[32]: `s.getSystem()`</summary>

Out[32]:

```js
{
  "linux_distro":"Ubuntu 14.04",
  "platform":"64bit",
  "os_name":"Linux",
  "hostname":"xps",
  "os_version":"3.13.0-24-generic"
}
```
</details>
Get CPU stats

 <details>
<summary>In[34]: `s.getCpu()`</summary>

Out[34]:

```js
{
  "softirq":0.0,
  "iowait":0.1,
  "system":1.1,
  "guest":0.0,
  "idle":96.4,
  "user":2.3,
  "guest_nice":0.0,
  "irq":0.0,
  "steal":0.0,
  "nice":0.0
}
```
</details>
Get CPU stats (per CPU core)

 <details>
<summary>In[35]: `s.getPerCpu()`</summary>

Out[35]:

```js
[
  {
    softirq: 0.0,
    iowait: 0.0,
    system: 1.570680628271919,
    idle: 96.1605584642101,
    user: 2.2687609075021196,
    irq: 0.0,
    steal: 0.0,
    nice: 0.0
  },
  {
    softirq: 0.0,
    iowait: 0.0,
    system: 1.9130434782591295,
    idle: 94.95652173913106,
    user: 3.130434782613757,
    irq: 0.0,
    steal: 0.0,
    nice: 0.0
  },
  {
    softirq: 0.0,
    iowait: 0.173913043478261,
    system: 0.8695652173944678,
    idle: 96.6956521739121,
    user: 2.260869565219289,
    irq: 0.0,
    steal: 0.0,
    nice: 0.0
  },
  {
    softirq: 0.0,
    iowait: 0.0,
    system: 0.6956521739126309,
    idle: 97.73913043481163,
    user: 1.3913043478252618,
    irq: 0.0,
    steal: 0.0,
    nice: 0.17391304347840486
  }
];
```
</details>
Get the number of physical and logical core:

 In[36]: `s.getCore()`

Out[36]:
```js
{"phys": 1, "log": 4}
```

Get load stats:

 In[37]: `s.getLoad()`

Out[37]:
```js
{"cpucore": 4, "min1": 0.05, "min5": 0.14, "min15": 0.22}
```

Get mem (aka RAM) stats:

 <details>
<summary>In[38]: `s.getMem()`</summary>

Out[38]:

```js
{
  "available":5266268160,
  "used":3007328256,
  "cached":2949533696,
  "percent":36.3,
  "free":5266268160,
  "inactive":2034712576,
  "active":3497422848,
  "total":8273596416,
  "buffers":183599104
}
```
</details>
Get swap stats:

 <details>
<summary>In[39]: `s.getMemSwap()`</summary>

Out[39]:

```js
{
  "used":41881600,
  "percent":0.5,
  "free":8448434176,
  "sout":61145088,
  "total":8490315776,
  "sin":5455872
}
```
</details>
Get network interfaces stats

 <details>
<summary>In[48]: `s.getNetwork()`</summary>

Out[48]:

```js
[
  {
    tx: 750,
    cumulative_rx: 164699607,
    rx: 750,
    cumulative_cx: 329399214,
    time_since_update: 1,
    cx: 1500,
    cumulative_tx: 164699607,
    interface_name: "lo"
  },
  {
    tx: 0,
    cumulative_rx: 5180644,
    rx: 0,
    cumulative_cx: 231328829,
    time_since_update: 1,
    cx: 0,
    cumulative_tx: 226148185,
    interface_name: "docker0"
  },
  {
    tx: 398,
    cumulative_rx: 6813463626,
    rx: 245,
    cumulative_cx: 10184194830,
    time_since_update: 1,
    cx: 643,
    cumulative_tx: 3370731204,
    interface_name: "wlan0"
  }
];
```
</details>
Get disk IO stats:

 <details>
<summary>In[49]: `s.getDiskIO()`</summary>

Out[49]:

```js
[
  {
    time_since_update: 21.43511390686035,
    read_bytes: 0,
    write_bytes: 475136,
    disk_name: "sda2"
  },
  {
    time_since_update: 21.43511390686035,
    read_bytes: 0,
    write_bytes: 0,
    disk_name: "sda3"
  },
  {
    time_since_update: 21.43511390686035,
    read_bytes: 0,
    write_bytes: 0,
    disk_name: "sda1"
  }
];
```
</details>
Get file system stats:

 <details>
<summary>In[50]: `s.getFs()`</summary>

Out[50]:

```js
[
  {
    mnt_point: "/",
    used: 84199280640,
    percent: 34.6,
    device_name: "/dev/sda2",
    fs_type: "ext4",
    size: 243020783616
  },
  {
    mnt_point: "/boot/efi",
    used: 3510272,
    percent: 0.7,
    device_name: "/dev/sda1",
    fs_type: "vfat",
    size: 535805952
  }
];
```
</details>
Get sensors stats:

 <details>
<summary>In[51]: `s.getSensors()`</summary>

Out[51]:

```js
[
  {
    type: "temperature_core",
    value: 27,
    label: "temp1"
  },
  {
    type: "temperature_core",
    value: 29,
    label: "temp2"
  },
  {
    type: "temperature_core",
    value: 55,
    label: "Physical id 0"
  },
  {
    type: "temperature_core",
    value: 54,
    label: "Core 0"
  },
  {
    type: "temperature_core",
    value: 55,
    label: "Core 1"
  },
  {
    type: "battery",
    value: 66,
    label: "Battery (%)"
  }
];
```
</details>
Get processes summary:

 <details>
<summary>In[52]: `s.getProcessCount()`</summary>

Out[52]:

```js
{"zombie": 2, "running": 1, "total": 228, "thread": 569, "sleeping": 226}
```
</details>
Get monitored system stats:

 <details>
<summary>In[53]: `s.getMonitor()`</summary>

Out[53]:

```js
[
  {
    regex: ".*python.*",
    count: 6,
    description: "Python programs",
    countmin: null,
    command: null,
    result: "CPU: 1.8% | MEM: 6.2%",
    countmax: null
  },
  {
    regex: ".*xeyes.*",
    count: 0,
    description: "Famous Xeyes",
    countmin: "1",
    command: null,
    result: "CPU: 0.0% | MEM: 0.0%",
    countmax: null
  }
];
```
</details>
Get full processlist:

 <details>
<summary>In[54]: `s.getProcessList()`</summary>

Out[54]:

```
[
  {
    "username":"root",
    "status":"S",
    "cpu_times":[
      4.4,
      2.49
    ],
    "name":"init",
    "memory_percent":0.0819338974147999,
    "cpu_percent":0.0,
    "pid":1,
    "io_counters":[
      0,
      0,
      0,
      0,
      0
    ],
    "cmdline":"/sbin/init",
    "memory_info":[
      6778880,
      38236160
    ],
    "time_since_update":20.550407886505127,
    "nice":0
  }
]
```
</details>
Get server date:

 In[55]: `s.getNow()`

Out[55]:

```js
"2014-05-30 21:34:53";
```

Get server uptime:

 In[56]: `s.getUptime()`

Out[56]:

```js
"9 days, 0:14:21";
```

Get server PsUtil version number:

 In[59]: `s.getPsUtilVersion()`

Out[59]:

```js
[2, 1, 0];
```

Get views (layout) for the CPU plugin:

 <details>
<summary>In[60]: `s.getViewsCpu()`</summary>

Out[60]:

```js
{
  "steal":{
    "decoration":"OK",
    "optional":true,
    "additional":false,
    "splittable":false
  },
  "nice":{
    "decoration":"DEFAULT",
    "optional":true,
    "additional":false,
    "splittable":false
  },
  "softirq":{
    "decoration":"DEFAULT",
    "optional":false,
    "additional":false,
    "splittable":false
  },
  "iowait":{
    "decoration":"OK_LOG",
    "optional":true,
    "additional":false,
    "splittable":false
  },
  "interrupts":{
    "decoration":"DEFAULT",
    "optional":true,
    "additional":false,
    "splittable":false
  },
  "system":{
    "decoration":"OK_LOG",
    "optional":false,
    "additional":false,
    "splittable":false
  },
  "time_since_update":{
    "decoration":"DEFAULT",
    "optional":false,
    "additional":false,
    "splittable":false
  },
  "idle":{
    "decoration":"DEFAULT",
    "optional":false,
    "additional":false,
    "splittable":false
  },
  "user":{
    "decoration":"OK_LOG",
    "optional":false,
    "additional":false,
    "splittable":false
  },
  "guest_nice":{
    "decoration":"DEFAULT",
    "optional":false,
    "additional":false,
    "splittable":false
  },
  "irq":{
    "decoration":"DEFAULT",
    "optional":true,
    "additional":false,
    "splittable":false
  },
  "cpucore":{
    "decoration":"DEFAULT",
    "optional":false,
    "additional":false,
    "splittable":false
  },
  "syscalls":{
    "decoration":"DEFAULT",
    "optional":true,
    "additional":false,
    "splittable":false
  },
  "total":{
    "decoration":"DEFAULT",
    "optional":false,
    "additional":false,
    "splittable":false
  },
  "soft_interrupts":{
    "decoration":"DEFAULT",
    "optional":true,
    "additional":false,
    "splittable":false
  },
  "ctx_switches":{
    "decoration":"CRITICAL",
    "optional":true,
    "additional":false,
    "splittable":false
  },
  "guest":{
    "decoration":"DEFAULT",
    "optional":false,
    "additional":false,
    "splittable":false
  }
}
```
</details>