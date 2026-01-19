# Troubleshooting

## Integration does not appear
- Verify files are located in: `config/custom_components/visonicalarm/`
- Restart Home Assistant
- Check Home Assistant logs

## Unable to connect to alarm
- Verify credentials by logging in via Visonic-GO / BW app
- Ensure Master User PIN is used
- Double-check hostname
- Confirm internet connectivity

## Sensors not created
- Verify zones are enabled in the alarm system
- Wait 10–30 seconds after setup
- Restart Home Assistant
- Review logs

## PIN code not accepted
- Confirm Master User PIN
- Check for typing errors
- Disable PIN requirement if configured
