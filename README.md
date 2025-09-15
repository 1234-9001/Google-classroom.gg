# Google-classroom.gg
for when you are bored in class
import React, { useState } from 'react';
import games from './games.json';

function App() {
  const [search, setSearch] = useState('');
  const filteredGames = games.filter(game =>
    game.title.toLowerCase().includes(search.toLowerCase())
  );

  return (
    <div>
      <h1>200+ Real Video Games Like Gladihoppers</h1>
      <input
        type="text"
        placeholder="Search games..."
        value={search}
        onChange={e => setSearch(e.target.value)}
        style={{ width: '300px', padding: '8px', margin: '20px 0' }}
      />
      <div style={{ display: 'flex', flexWrap: 'wrap', gap: '20px' }}>
        {filteredGames.map(game => (
          <div
            key={game.id}
            style={{ border: '1px solid #ccc', padding: '10px', width: '220px' }}
          >
            <img src={game.thumbnail} alt={game.title} style={{ width: '200px', height: '120px', objectFit: 'cover' }} />
            <h3>{game.title}</h3>
            <p>{game.description}</p>
            <a href={game.url} target="_blank" rel="noopener noreferrer">Play Now</a>
          </div>
        ))}
      </div>
    </div>
  );
}

export default App;
