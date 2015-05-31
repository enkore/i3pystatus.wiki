    #-------------------------------------------------------------------------------
    # ArchLinux update count indicator
    # https://gist.github.com/richese/3dc938c704ea1668148e
    #-------------------------------------------------------------------------------
    import subprocess
    from i3pystatus import IntervalModule,formatp
     
    class ArchUpdates(IntervalModule):
     
        settings = (
            "format",
            "color",
        )
     
        interval = 60*10
        format = "Update count: {count}"
        color = "#00FF00"
     
        # clicking on it after installing updates will dismiss the notification
        on_leftclick = "run"
     
        def run(self):
            command = ["checkupdates"]
            checkupdates = subprocess.Popen(command, stdout=subprocess.PIPE,
                                            stderr=subprocess.DEVNULL)
            output = checkupdates.communicate()[0].decode("UTF-8").strip()
     
            updates_count = len(output.split("\n")) if len(output) > 0 else 0
     
            if updates_count == 0:
                self.output = {}
                return
     
            fdict = {
                "count": updates_count,
            }
            self.output = {
                "full_text": formatp(self.format, **fdict).strip(),
                "color": self.color,
            }
            return

Usage:

    status.register(ArchUpdates,
        format = "U {count}"
        );