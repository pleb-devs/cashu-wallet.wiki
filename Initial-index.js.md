```javascript
import React, { useState } from "react";

const Wallet = () => {
  const [formData, setFormData] = useState({
    mintuUrl: "",
    mintAmount: "",
    meltInvoice: "",
    swapAmount: "",
    swapToken: "",
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData((prevData) => ({
      ...prevData,
      [name]: value,
    }));
  };

  const handleSetMint = () => {
    console.log("Set Mint:", formData.mintuUrl);
  };

  const handleMint = () => {
    console.log("Mint Amount:", formData.mintAmount);
  };

  const handleMelt = () => {
    console.log("Melt Invoice:", formData.meltInvoice);
  };

  const handleSwapSend = () => {
    console.log("Swap to Send Amount:", formData.swapAmount);
  };

  const handleSwapClaim = () => {
    console.log("Swap to Claim Token:", formData.swapToken);
  };

  return (
    <main>
      <div className="cashu-operations-container">
        <div className="section">
          <label htmlFor="mintu-url">Mintu URL:</label>
          <input
            type="text"
            name="mintuUrl"
            className="mintu-url"
            value={formData.mintuUrl}
            onChange={handleChange}
          />
          <button className="mint-connect-button" onClick={handleSetMint}>
            Set Mint
          </button>
        </div>

        <div className="section">
          <h2>Minting Tokens</h2>
          <label htmlFor="mint-amount">Amount:</label>
          <input
            type="number"
            name="mintAmount"
            className="mint-amount"
            value={formData.mintAmount}
            onChange={handleChange}
          />
          <button className="mint-button" onClick={handleMint}>
            Mint
          </button>
        </div>

        <div className="section">
          <h2>Melt Tokens</h2>
          <label htmlFor="melt-invoice">Bolt11 Invoice:</label>
          <input
            type="text"
            name="meltInvoice"
            className="melt-invoice"
            value={formData.meltInvoice}
            onChange={handleChange}
          />
          <button className="melt-button" onClick={handleMelt}>
            Melt
          </button>
        </div>

        <div className="section">
          <h2>Swap Tokens</h2>
          <label htmlFor="swap-amount">Amount:</label>
          <input
            type="number"
            name="swapAmount"
            className="swap-amount"
            value={formData.swapAmount}
            onChange={handleChange}
          />
          <button className="swap-send-button" onClick={handleSwapSend}>
            Swap to Send
          </button>
          <label htmlFor="swap-token">Token:</label>
          <input
            type="text"
            name="swapToken"
            className="swap-token"
            value={formData.swapToken}
            onChange={handleChange}
          />
          <button className="swap-claim-button" onClick={handleSwapClaim}>
            Swap to Claim
          </button>
        </div>
      </div>

      <div className="data-display-container">
        <h2>Data Display</h2>
        <pre id="data-output" className="data-output">
          {JSON.stringify(formData, null, 2)}
        </pre>
      </div>
    </main>
  );
};

export default Wallet;

```