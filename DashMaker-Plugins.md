Plugins can extend the functionality of DashMaker to do anything you like! Write LUA code or even create dynamic UI objects on the fly!

One example is the [DashMaker OBD Scanner](https://play.google.com/store/apps/details?id=slide.dashmaker.scan) which can scan the list of all PIDs that your vehicle can respond to.

Learn more about LUA [here](https://github.com/appwiki/dashmaker/wiki/Lua)

Extend LUA with the [DashMaker API](https://github.com/appwiki/dashmaker/wiki/DashMaker-API)

Here is the code for the DashMaker OBD Scanner - only 34 lines!!

    yItem = 200
    var_scrollheight = 0

    -- set up pid list and scrolling bounds
    for pidNo, pid in pairs(pids) do
        pid.layer_bg = dm_add_layer{type='shape', parent='scroll1', x="{width}/2", y=yItem, shape='Square', width="{width}", height=220, color='000000'}
        dm_add_layer{type='text', parent='scroll1', x=40, y=yItem - 40, text=pid.tag_nosub..': '..pid.name, alignment='cl', text_size=37, color='ffffff'}
        pid.layer_no_data = dm_add_layer{type='text', parent='scroll1', x=40, y=yItem + 40, text='Waiting for data', alignment='cl', text_size=37, color='67cdec'}
        pid.layer_data = dm_add_layer{type='text', parent='scroll1', x=40, y=yItem + 40, text='Latest value: '..pid.tag_full, alignment='cl', text_size=37, color='67cdec', opacity=0}
        dm_add_layer{type='shape', parent='scroll1', x="{width}/2", y=yItem + 110, shape='Square', width="{width} - 40", height=4, color='ffffff', opacity=20}
        pid.layer_bg_hi = dm_add_layer{type='shape', parent='scroll1', x="{width}/2", y=yItem, shape='Square', width="{width}", height=220, color='ffffff', opacity=0}
        yItem = yItem + 220
        var_scrollheight = yItem
    end

    function on_obd_response(cmd, response)
        for pidNo, pid in pairs(pids) do
            dm_update_layer{name=pid.layer_bg_hi, opacity=0}
            if (pid.pid == cmd) then
                -- highlight pid we just scanned
                dm_update_layer{name=pid.layer_bg_hi, opacity=15}
                if (dm_tag(pid.tag_full) ~= '_') then
                    -- received good data
                    dm_update_layer{name=pid.layer_bg, color='016003'}
                    dm_update_layer{name=pid.layer_no_data, opacity=0}
                    dm_update_layer{name=pid.layer_data, opacity=100}
                else
                    -- received no data
                    dm_update_layer{name=pid.layer_no_data, text='No data received'}
                end
            end
        end
    end

The first section sets up a vertical scrolling list of pids.
The height of the scrolling region is stored in var_scrollheight - note this variable must begin with var_ so that the scrollable layer in the plugin can respond to changes in this value.

The on_obd_response code finds the relevant pids in the list by matching the cmd to the pid.pid - note that more than one pid could use the same command, e.g. cmd: '0124' relates to 2 sensors: 'O2 Sensor1 Equivalence Ratio' and 'O2 Sensor1 Voltage'

If the PID is matched, the background color is changed to green and the pids value is shown (by changing the opacity on the pid.layer_data layer).

<img src='https://s3.amazonaws.com/carfrenzy/wiki/obd-scanner.png' width='200'>