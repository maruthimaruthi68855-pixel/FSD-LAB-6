import { useState, useEffect } from 'react';
import './App.css';

function App() {
  const [permission, setPermission] = useState(Notification.permission);
  const [product, setProduct] = useState(null);
  const [deferredPrompt, setDeferredPrompt] = useState(null);

  useEffect(() => {
    window.addEventListener('beforeinstallprompt', (e) => {
      e.preventDefault();
      setDeferredPrompt(e);
    });
  }, []);

  const handleInstallClick = async () => {
    if (deferredPrompt) {
      deferredPrompt.prompt();
      const { outcome } = await deferredPrompt.userChoice;
      if (outcome === 'accepted') {
        console.log('User installed the PWA');
      }
      setDeferredPrompt(null);
    }
  };

  const requestNotificationPermission = async () => {
    if (!('Notification' in window)) {
      alert("This browser does not support notifications.");
      return;
    }
    const status = await Notification.requestPermission();
    setPermission(status);
  };

  const sendTestNotification = async () => {
    if (permission === 'granted') {
      const registration = await navigator.serviceWorker.ready;
      registration.showNotification('🎉 50% OFF Flash Sale!', {
        body: 'Wireless Headphones are now only $49.99. Click to buy!',
        icon: 'https://fakestoreapi.com/img/81fPKd-2AYL._AC_SL1500_.jpg',
        badge: 'https://cdn-icons-png.flaticon.com/512/1163/1163337.png',
        data: { url: 'http://localhost:5173' }
      });
    } else {
      alert("Please enable notifications first.");
    }
  };

  const fetchSampleProduct = async () => {
    const res = await fetch('https://fakestoreapi.com/products/1');
    const data = await res.json();
    setProduct(data);
  };

  return (
    <div style={{ padding: '20px', fontFamily: 'sans-serif', maxWidth: '500px', margin: '0 auto' }}>
      <h1>PWA Deal Alerts</h1>
      
      {deferredPrompt && (
        <div style={{ padding: '15px', background: '#e0f7fa', borderRadius: '8px', marginBottom: '20px' }}>
          <p>Get the best experience by installing our app!</p>
          <button onClick={handleInstallClick} style={{ padding: '10px', background: '#00838f', color: 'white', border: 'none', borderRadius: '5px', cursor: 'pointer' }}>
            Install App
          </button>
        </div>
      )}

      <div style={{ padding: '15px', background: '#f4f4f4', borderRadius: '8px', marginBottom: '20px' }}>
        <p><strong>Push Permission Status:</strong> {permission}</p>
        
        <div style={{ display: 'flex', gap: '10px', flexWrap: 'wrap' }}>
          {permission !== 'granted' && (
            <button onClick={requestNotificationPermission} style={{ padding: '10px', background: 'blue', color: 'white', border: 'none', borderRadius: '5px', cursor: 'pointer' }}>
              Enable Background Alerts
            </button>
          )}

          {permission === 'granted' && (
            <button onClick={sendTestNotification} style={{ padding: '10px', background: 'green', color: 'white', border: 'none', borderRadius: '5px', cursor: 'pointer' }}>
              Send Test Notification
            </button>
          )}
        </div>
      </div>

      <button onClick={fetchSampleProduct} style={{ padding: '10px', cursor: 'pointer' }}>
        Fetch App Data (Standard API Call)
      </button>

      {product && (
        <div style={{ marginTop: '20px', border: '1px solid #ccc', padding: '15px' }}>
          <h3>{product.title}</h3>
          <p>${product.price}</p>
        </div>
      )}
    </div>
  );
}

export default App;
