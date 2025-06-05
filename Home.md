import React from "react";

const App = () => {
  return (
    <div style={{
      fontFamily: 'Segoe UI, sans-serif',
      background: 'linear-gradient(135deg, #EAF6FF, #FFFFFF)',
      minHeight: '100vh',
      padding: '50px 20px',
      textAlign: 'center',
    }}>
      <header style={{ marginBottom: '40px' }}>
        <h1 style={{
          fontSize: '3.2rem',
          color: '#1A1A1A',
          marginBottom: '20px'
        }}>
          Your Mind Deserves a Flow State.
        </h1>
        <p style={{
          fontSize: '1.2rem',
          color: '#444',
          maxWidth: '600px',
          margin: '0 auto'
        }}>
          MindFlow AI helps you brain dump, declutter, and prioritize — turning mental chaos into crystal-clear, calendar-backed action.
        </p>
      </header>

      {/* IMAGE BLOCK */}
      <div style={{ marginBottom: '40px' }}>
        <img 
          src="https://res.cloudinary.com/dybrwhwjl/image/upload/v1749140600/IMG_4802_1_xcnbsg.jpg" 
          alt="MindFlow AI Screenshot"
          width="100%"
          onError={(e) => {
            e.currentTarget.src = "https://i.postimg.cc/BZ7xfgNH/mindflow-placeholder.jpg"; // Fallback image
          }}
          style={{
            maxWidth: '600px',
            borderRadius: '15px',
            boxShadow: '0 8px 20px rgba(0, 0, 0, 0.1)'
          }}
        />
      </div>

      {/* HYPE CTA SECTION */}
      <div style={{ marginBottom: '60px' }}>
        <h2 style={{ fontSize: '1.8rem', color: '#1A1A1A', marginBottom: '10px' }}>
          Ready to experience emotional clarity like never before?
        </h2>
        <p style={{ fontSize: '1rem', color: '#666' }}>
          Be the first to try the AI-powered wellness + productivity tool that works with your brain, not against it.
        </p>
      </div>

      {/* JOIN WAITLIST BUTTON */}
      <a 
        href="https://mindflowai.beehiiv.com/subscribe" 
        target="_blank" 
        rel="noopener noreferrer"
        style={{
          display: 'inline-block',
          backgroundColor: '#4A90E2',
          color: '#fff',
          fontWeight: 'bold',
          padding: '16px 40px',
          fontSize: '18px',
          borderRadius: '50px',
          textDecoration: 'none',
          transition: '0.3s ease',
        }}
        onMouseOver={e => e.currentTarget.style.backgroundColor = '#357ABD'}
        onMouseOut={e => e.currentTarget.style.backgroundColor = '#4A90E2'}
      >
        Join the Waitlist Now
      </a>

      <footer style={{ marginTop: '60px', color: '#AAA', fontSize: '0.9rem' }}>
        &copy; {new Date().getFullYear()} MindFlow AI. All rights reserved.
      </footer>
    </div>
  );
};

export default App;
