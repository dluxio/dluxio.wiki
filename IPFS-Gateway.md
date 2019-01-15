## IPFS Upload
Upload assets to IPFS from dlux.

## IPFS Pinning
dlux pins content that is uploaded to IPFS and .

Others are encouraged to build competing pinning services and bid in [Open Markets](https://github.com/dluxio/dluxio/wiki/Open-Markets).

## IPFS API
### `js-ipfs-api` ([GitHub Source](https://github.com/ipfs/js-ipfs-http-client))

```javascript
const ipfs = window.IpfsApi({ host: 'ipfs.infura.io', port: '5001', protocol: 'https'}) // Connect to IPFS
        const buf = buffer.Buffer(reader.result) // Convert data into buffer
        ipfs.files.add(buf, (err, result) => { // Upload buffer to IPFS
          if(err) {
            console.error(err)
            return
          }
          let url = `https://dlux.io/ipfs/${result[0].hash}`
          console.log(`Url --> ${url}`)
```
[Next: Open Market](https://github.com/dluxio/dluxio/wiki/Open-Market)