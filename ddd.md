function Test-Port($hostname, $port)
{
	$connectedToPort="true";
    # This works no matter in which form we get $host - hostname or ip address
    try {
        $ip = [System.Net.Dns]::GetHostAddresses($hostname) | 
            select-object IPAddressToString -expandproperty  IPAddressToString
        if($ip.GetType().Name -eq "Object[]")
        {
            #If we have several ip's for that address, let's take first one
            $ip = $ip[0]
        }
    } catch {
        Write-Host "Possibly $hostname is wrong hostname or IP"
        return
    }
    $t = New-Object Net.Sockets.TcpClient
    # We use Try\Catch to remove exception info from console if we can't connect
    try
    {
        $t.Connect($ip,$port)
    } catch {}

    if($t.Connected)
    {
        $t.Close()
        $msg = "Port $port is operational"
    }
    else
    {
        $msg = "Port $port on $ip is closed, "
        $msg += "You may need to contact your IT team to open it. "
		$connectedToPort="false";
    }
    Write-Host $msg
	
	return $connectedToPort
}


$connectedToPort=Test-Port localhost 22


if ( $connectedToPort -eq "false" )
{
	Write-Host "Going to restart"
	Restart-Service "iPod Service"
	Write-Host "Restart complete"
}